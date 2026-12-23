[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Pipe: von SQS zu Step Functions

**Dienst:** EventBridge Pipes, SQS, Step Functions · **Stichwörter:** eventbridge pipes, pipe, sqs, step functions, fire_and_forget, create-pipe, pipes.amazonaws.com, queue startet workflow, ohne lambda, filter

## Ziel
Jede Nachricht in der Queue `auftrag-queue` startet die State Machine `auftrag-ablauf`, ohne Lambda.

## Voraussetzungen
Keine.

## Schritte in der Konsole
1. CLI-Schritt 1 und 2 ausführen (Queue und State Machine).
2. **EventBridge → Pipes → Create pipe**, Name `auftrag-pipe`.
3. Tab **Build pipe**: Source **SQS** → `auftrag-queue`, Batch size 1.
4. Filtering und Enrichment überspringen.
5. Target **Step Functions state machine** → `auftrag-ablauf`, Aufruf asynchron (**FIRE_AND_FORGET**).
6. Tab **Pipe settings**: **Create a new role for this specific resource** → **Create pipe**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. Queue
QUEUE_URL=$(aws sqs create-queue --queue-name auftrag-queue --query QueueUrl --output text)

# 2. State Machine
cat > trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "states.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
aws iam create-role --role-name auftrag-ablauf-rolle --assume-role-policy-document file://trust.json
cat > ablauf.json <<'EOF'
{
  "QueryLanguage": "JSONata",
  "StartAt": "Lesen",
  "States": {
    "Lesen": {
      "Type": "Pass",
      "Output": "{% $parse($states.input[0].body) %}",
      "End": true
    }
  }
}
EOF
sleep 10
SM_ARN=$(aws stepfunctions create-state-machine --name auftrag-ablauf \
  --definition file://ablauf.json \
  --role-arn arn:aws:iam::$KONTO:role/auftrag-ablauf-rolle \
  --query stateMachineArn --output text)

# 3. Rolle für die Pipe
cat > trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "pipes.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
aws iam create-role --role-name auftrag-pipe-rolle --assume-role-policy-document file://trust.json
cat > rechte.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["sqs:ReceiveMessage", "sqs:DeleteMessage", "sqs:GetQueueAttributes"],
      "Resource": "arn:aws:sqs:eu-central-1:$KONTO:auftrag-queue"
    },
    {
      "Effect": "Allow",
      "Action": "states:StartExecution",
      "Resource": "$SM_ARN"
    }
  ]
}
EOF
aws iam put-role-policy --role-name auftrag-pipe-rolle \
  --policy-name rechte --policy-document file://rechte.json
sleep 10

# 4. Pipe
aws pipes create-pipe --name auftrag-pipe \
  --source arn:aws:sqs:eu-central-1:$KONTO:auftrag-queue \
  --source-parameters '{"SqsQueueParameters": {"BatchSize": 1}}' \
  --target $SM_ARN \
  --target-parameters '{"StepFunctionStateMachineParameters": {"InvocationType": "FIRE_AND_FORGET"}}' \
  --role-arn arn:aws:iam::$KONTO:role/auftrag-pipe-rolle
```
Die State Machine erhält immer eine **Liste**, darum `$states.input[0].body`.

Nur bestimmte Nachrichten, in `--source-parameters` ergänzen:
```json
{
  "SqsQueueParameters": { "BatchSize": 1 },
  "FilterCriteria": {
    "Filters": [
      { "Pattern": "{\"body\": {\"typ\": [\"express\"]}}" }
    ]
  }
}
```
Nachrichten, die nicht passen, löscht die Pipe aus der Queue.

## Prüfen, ob es geht
```bash
aws pipes describe-pipe --name auftrag-pipe --query CurrentState   # warten bis RUNNING
aws sqs send-message --queue-url $QUEUE_URL --message-body '{"id": "A-100", "typ": "express"}'
sleep 15
EXEC=$(aws stepfunctions list-executions --state-machine-arn $SM_ARN \
  --query 'executions[0].executionArn' --output text)
aws stepfunctions describe-execution --execution-arn $EXEC --query '[status,output]'
```
Erwartet: `RUNNING`, danach eine Ausführung mit `SUCCEEDED` und `A-100` im Output.

## Typische Fehler
- Pipe auf `CREATE_FAILED` → `StateReason` mit `describe-pipe` lesen, meist fehlt ein Recht in der Rolle.
- `REQUEST_RESPONSE` abgelehnt → geht nur mit Express, bei Standard `FIRE_AND_FORGET`.
- Feld nicht gefunden → `[0]` vergessen oder `body` nicht mit `$parse` eingelesen.
- Nachricht kommt immer wieder → DLQ an der **Quell-Queue** einrichten, siehe [Queue mit DLQ](../sqs/queue-mit-dead-letter-queue.md).

## Aufräumen
```bash
aws pipes delete-pipe --name auftrag-pipe
aws iam delete-role-policy --role-name auftrag-pipe-rolle --policy-name rechte
aws iam delete-role --role-name auftrag-pipe-rolle
aws stepfunctions delete-state-machine --state-machine-arn $SM_ARN
aws iam delete-role --role-name auftrag-ablauf-rolle
aws sqs delete-queue --queue-url $QUEUE_URL
```

## Mehr dazu
- [AWS: SQS als Quelle](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-pipes-sqs.html)
- [AWS: Rechte für Pipes](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-pipes-permissions.html)
- [Ausführung fehlgeschlagen](../step-functions/fehlersuche-ausfuehrung-fehlgeschlagen.md)
