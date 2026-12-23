[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Auf eine Bestätigung warten mit Task Token

**Dienst:** Step Functions, SQS · **Stichwörter:** step functions, task token, waitForTaskToken, callback, freigabe, bestätigung, approval, send-task-success, send-task-failure, SendTaskSuccess, States.Timeout, mensch entscheidet

## Ziel
State Machine `freigabe-ablauf` schickt eine Anfrage mit Token in die Queue `freigabe-queue` und wartet. Erst wenn jemand das Token zurückschickt, geht es weiter.

## Voraussetzungen
Keine.

## Schritte in der Konsole
1. **SQS → Create queue**: **Standard**, Name `freigabe-queue`.
2. **Step Functions → State machines → Create state machine → Create from blank**, Name `freigabe-ablauf`, Typ **Standard** → **Continue**.
3. Auf **Code** wechseln und den Inhalt von `ablauf.json` (unten) einfügen. `111122223333` durch deine Kontonummer ersetzen.
4. **Create** → **Confirm**. Die Konsole legt die Rolle mit `sqs:SendMessage` an.
5. **Start execution** → Input `{"id": "A-100"}` → **Start execution**.
6. **SQS → `freigabe-queue` → Send and receive messages → Poll for messages**, Nachricht öffnen, `token` kopieren.
7. Freigeben geht nur per CLI: `aws stepfunctions send-task-success` wie unter «Prüfen», mit deinem Token.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. Queue
QUEUE_URL=$(aws sqs create-queue --queue-name freigabe-queue --query QueueUrl --output text)

# 2. Rolle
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
aws iam create-role --role-name freigabe-ablauf-rolle --assume-role-policy-document file://trust.json
cat > rechte.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:eu-central-1:111122223333:freigabe-queue"
    }
  ]
}
EOF

# 3. Ablauf
cat > ablauf.json <<'EOF'
{
  "QueryLanguage": "JSONata",
  "StartAt": "FreigabeHolen",
  "States": {
    "FreigabeHolen": {
      "Type": "Task",
      "Resource": "arn:aws:states:::sqs:sendMessage.waitForTaskToken",
      "Arguments": {
        "QueueUrl": "https://sqs.eu-central-1.amazonaws.com/111122223333/freigabe-queue",
        "MessageBody": {
          "bestellung": "{% $states.input.id %}",
          "token": "{% $states.context.Task.Token %}"
        }
      },
      "TimeoutSeconds": 3600,
      "Catch": [
        { "ErrorEquals": ["States.Timeout"], "Next": "ZuSpaet" },
        { "ErrorEquals": ["Abgelehnt"], "Next": "Abgelehnt" }
      ],
      "Next": "Freigegeben"
    },
    "Freigegeben": { "Type": "Succeed" },
    "Abgelehnt": { "Type": "Fail", "Error": "Abgelehnt" },
    "ZuSpaet": { "Type": "Fail", "Error": "ZuSpaet" }
  }
}
EOF
sed -i "s/111122223333/$KONTO/g" rechte.json ablauf.json   # echte Kontonummer einsetzen

aws iam put-role-policy --role-name freigabe-ablauf-rolle \
  --policy-name rechte --policy-document file://rechte.json
sleep 10
SM_ARN=$(aws stepfunctions create-state-machine --name freigabe-ablauf \
  --definition file://ablauf.json \
  --role-arn arn:aws:iam::$KONTO:role/freigabe-ablauf-rolle \
  --query stateMachineArn --output text)
```

## Prüfen, ob es geht
```bash
# Starten: bleibt auf RUNNING
EXEC=$(aws stepfunctions start-execution --state-machine-arn $SM_ARN \
  --input '{"id": "A-100"}' --query executionArn --output text)

# Token aus der Queue holen
TOKEN=$(aws sqs receive-message --queue-url $QUEUE_URL --wait-time-seconds 10 \
  --query 'Messages[0].Body' --output text \
  | python3 -c 'import json,sys; print(json.load(sys.stdin)["token"])')

# Freigeben
aws stepfunctions send-task-success --task-token "$TOKEN" --task-output '{"freigabe": "ja"}'
sleep 3
aws stepfunctions describe-execution --execution-arn $EXEC --query '{Status:status,Output:output}'
```
Erwartet: `SUCCEEDED` und Output `{"freigabe":"ja"}`.

Ablehnen statt freigeben (neuer Start, neues Token). Erwartet: `FAILED`.
```bash
aws stepfunctions send-task-failure --task-token "$TOKEN" --error Abgelehnt --cause "Zu teuer"
```

Gibt eine Lambda-Funktion frei, braucht ihre Rolle:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["states:SendTaskSuccess", "states:SendTaskFailure"],
      "Resource": "*"
    }
  ]
}
```

## Typische Fehler
- Ablauf geht sofort weiter → `.waitForTaskToken` fehlt am Ende von `Resource`.
- Ablauf hängt → Token steht nicht in der Nachricht, `$states.context.Task.Token` prüfen.
- `TaskTimedOut` → Zeit abgelaufen oder Token schon benutzt, neu starten.
- `InvalidOutput` → `--task-output` muss gültiges JSON sein.
- Typ Express → kann nicht auf ein Token warten, Standard nehmen.

## Aufräumen
```bash
aws stepfunctions delete-state-machine --state-machine-arn $SM_ARN
aws iam delete-role-policy --role-name freigabe-ablauf-rolle --policy-name rechte
aws iam delete-role --role-name freigabe-ablauf-rolle
aws sqs delete-queue --queue-url $QUEUE_URL
```

## Mehr dazu
- [AWS: Auf ein Task Token warten](https://docs.aws.amazon.com/step-functions/latest/dg/connect-to-resource.html#connect-wait-token)
- [SNS und SQS direkt aufrufen](sns-und-sqs-direkt-aufrufen.md)
