[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# SNS-Zustellungen in CloudWatch Logs protokollieren

**Dienst:** SNS, CloudWatch, IAM · **Stichwörter:** sns, delivery status logging, zustellung protokollieren, SQSSuccessFeedbackRoleArn, SQSFailureFeedbackRoleArn, SuccessFeedbackSampleRate, log group sns, providerResponse

## Ziel
Für jede Zustellung an SQS steht im Log, ob sie geklappt hat und warum nicht.

## Voraussetzungen
Keine. Geht nicht für E-Mail.

## Schritte in der Konsole
1. SNS → **Topics** → Topic → **Edit**.
2. **Delivery status logging** aufklappen.
3. **Amazon SQS** anhaken.
4. **Success sample rate** auf `100` setzen.
5. **Create a new service role** → **Create new roles** → bestätigen.
6. **Save changes**.

## Schritte mit der CLI
```bash
# 1. Rolle: SNS darf Logs schreiben
cat > trust-sns.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "sns.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
cat > log-policy.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["logs:CreateLogGroup", "logs:CreateLogStream", "logs:PutLogEvents"],
      "Resource": "arn:aws:logs:*:*:*"
    }
  ]
}
EOF
ROLLE_ARN=$(aws iam create-role --role-name sns-log-rolle \
  --assume-role-policy-document file://trust-sns.json --query Role.Arn --output text)
aws iam put-role-policy --role-name sns-log-rolle \
  --policy-name logs-schreiben --policy-document file://log-policy.json
sleep 10

# 2. Topic und Queue mit Abo (Queue ohne Policy, das ergibt einen Fehler im Log)
TOPIC_ARN=$(aws sns create-topic --name log-topic --query TopicArn --output text)
QUEUE_URL=$(aws sqs create-queue --queue-name log-ziel --query QueueUrl --output text)
QUEUE_ARN=$(aws sqs get-queue-attributes --queue-url "$QUEUE_URL" \
  --attribute-names QueueArn --query Attributes.QueueArn --output text)
aws sns subscribe --topic-arn "$TOPIC_ARN" --protocol sqs --notification-endpoint "$QUEUE_ARN"

# 3. Protokoll einschalten: Fehler, Erfolge, 100 % der Erfolge
aws sns set-topic-attributes --topic-arn "$TOPIC_ARN" \
  --attribute-name SQSFailureFeedbackRoleArn --attribute-value "$ROLLE_ARN"
aws sns set-topic-attributes --topic-arn "$TOPIC_ARN" \
  --attribute-name SQSSuccessFeedbackRoleArn --attribute-value "$ROLLE_ARN"
aws sns set-topic-attributes --topic-arn "$TOPIC_ARN" \
  --attribute-name SQSSuccessFeedbackSampleRate --attribute-value 100
```
Für andere Ziele ersetzt du `SQS` durch `Lambda`, `HTTP`, `Firehose` oder `Application`.

## Prüfen, ob es geht
```bash
aws sns publish --topic-arn "$TOPIC_ARN" --message test
sleep 60
KONTO=$(aws sts get-caller-identity --query Account --output text)
for GRUPPE in $(aws logs describe-log-groups \
  --log-group-name-prefix "sns/eu-central-1/$KONTO/log-topic" \
  --query 'logGroups[].logGroupName' --output text); do
  aws logs tail "$GRUPPE" --since 10m
done
```
Erwartet: ein JSON-Eintrag mit `"status":"FAILURE"` und dem Grund. Mit richtiger Queue Policy steht dort `SUCCESS`.

## Typische Fehler
- Keine Log Group → Trust Policy der Rolle nennt nicht `sns.amazonaws.com`, oder es wurde noch nichts gesendet.
- Nur Fehler im Log → Sample Rate steht auf 0.

## Aufräumen
```bash
aws sns delete-topic --topic-arn "$TOPIC_ARN"
aws sqs delete-queue --queue-url "$QUEUE_URL"
for GRUPPE in $(aws logs describe-log-groups \
  --log-group-name-prefix "sns/eu-central-1/$KONTO/log-topic" \
  --query 'logGroups[].logGroupName' --output text); do
  aws logs delete-log-group --log-group-name "$GRUPPE"
done
aws iam delete-role-policy --role-name sns-log-rolle --policy-name logs-schreiben
aws iam delete-role --role-name sns-log-rolle
rm -f trust-sns.json log-policy.json
```

## Mehr dazu
- [AWS: Rechte und Log Groups](https://docs.aws.amazon.com/sns/latest/dg/topics-attrib-prereq.html)
- [AWS: Delivery Status Logging](https://docs.aws.amazon.com/sns/latest/dg/topics-attrib.html)
- [Fehlersuche SNS](fehlersuche-mail-oder-nachricht-kommt-nicht.md)
