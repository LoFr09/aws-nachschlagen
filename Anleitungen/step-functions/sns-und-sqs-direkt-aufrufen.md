[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# SNS und SQS direkt aufrufen, ohne Lambda

**Dienst:** Step Functions, SNS, SQS · **Stichwörter:** step functions, sns publish, sqs sendmessage, arn:aws:states:::sns:publish, arn:aws:states:::sqs:sendMessage, ohne lambda, direkte integration, sns:Publish, sqs:SendMessage, mail senden

## Ziel
State Machine `melde-ablauf` legt eine Bestellung in die Queue `versand-queue` und schickt danach eine Mail über das Topic `bestell-meldung`.

## Voraussetzungen
Ein Postfach, in dem du die Bestätigungsmail anklicken kannst.

## Schritte in der Konsole
1. **SNS → Topics → Create topic**: **Standard**, Name `bestell-meldung`. Darin **Create subscription**, Protocol **Email**, Adresse eintragen, Mail bestätigen.
2. **SQS → Create queue**: **Standard**, Name `versand-queue`.
3. **Step Functions → State machines → Create state machine → Create from blank**, Name `melde-ablauf`, Typ **Standard** → **Continue**.
4. Auf **Code** wechseln und den Inhalt von `ablauf.json` (unten) einfügen. `111122223333` durch deine Kontonummer ersetzen.
5. **Create** → **Confirm**. Die Konsole legt die Rolle mit den Rechten an.
6. **Start execution** → Input aus «Prüfen» einfügen → **Start execution**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
MAIL=kontakt@example.com   # deine Adresse

# 1. Topic und Queue
TOPIC_ARN=$(aws sns create-topic --name bestell-meldung --query TopicArn --output text)
aws sns subscribe --topic-arn $TOPIC_ARN --protocol email --notification-endpoint $MAIL   # Mail bestätigen
QUEUE_URL=$(aws sqs create-queue --queue-name versand-queue --query QueueUrl --output text)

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
aws iam create-role --role-name melde-ablauf-rolle --assume-role-policy-document file://trust.json
cat > rechte.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sns:Publish",
      "Resource": "arn:aws:sns:eu-central-1:111122223333:bestell-meldung"
    },
    {
      "Effect": "Allow",
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:eu-central-1:111122223333:versand-queue"
    }
  ]
}
EOF

# 3. Ablauf
cat > ablauf.json <<'EOF'
{
  "QueryLanguage": "JSONata",
  "StartAt": "InQueue",
  "States": {
    "InQueue": {
      "Type": "Task",
      "Resource": "arn:aws:states:::sqs:sendMessage",
      "Arguments": {
        "QueueUrl": "https://sqs.eu-central-1.amazonaws.com/111122223333/versand-queue",
        "MessageBody": "{% $states.input %}"
      },
      "Output": "{% $states.input %}",
      "Next": "MailSenden"
    },
    "MailSenden": {
      "Type": "Task",
      "Resource": "arn:aws:states:::sns:publish",
      "Arguments": {
        "TopicArn": "arn:aws:sns:eu-central-1:111122223333:bestell-meldung",
        "Subject": "Neue Bestellung",
        "Message": "{% 'Bestellung ' & $states.input.id & ' ist im Versand.' %}"
      },
      "End": true
    }
  }
}
EOF
sed -i "s/111122223333/$KONTO/g" rechte.json ablauf.json   # echte Kontonummer einsetzen

aws iam put-role-policy --role-name melde-ablauf-rolle \
  --policy-name rechte --policy-document file://rechte.json
sleep 10
SM_ARN=$(aws stepfunctions create-state-machine --name melde-ablauf \
  --definition file://ablauf.json \
  --role-arn arn:aws:iam::$KONTO:role/melde-ablauf-rolle \
  --query stateMachineArn --output text)
```

## Prüfen, ob es geht
```bash
EXEC=$(aws stepfunctions start-execution --state-machine-arn $SM_ARN \
  --input '{"id": "A-100", "menge": 2}' \
  --query executionArn --output text)
sleep 5
aws stepfunctions describe-execution --execution-arn $EXEC --query '{Status:status,Output:output}'
aws sqs receive-message --queue-url $QUEUE_URL --wait-time-seconds 10 --query 'Messages[0].Body'
```
Erwartet: `SUCCEEDED`, in der Queue der Text mit `A-100`, dazu die Mail «Bestellung A-100 ist im Versand.»

## Typische Fehler
- «not authorized» im Fehlertext → Recht fehlt oder ARN in `rechte.json` falsch.
- Keine Mail, aber `SUCCEEDED` → Abo nicht bestätigt, Spam prüfen.
- Zweiter Schritt findet `id` nicht → am ersten Schritt fehlt `"Output": "{% $states.input %}"`.
- Queue oder Topic verschlüsselt mit eigenem KMS Key → Rolle braucht `kms:GenerateDataKey` und `kms:Decrypt` auf den Key.

## Aufräumen
```bash
aws stepfunctions delete-state-machine --state-machine-arn $SM_ARN
aws iam delete-role-policy --role-name melde-ablauf-rolle --policy-name rechte
aws iam delete-role --role-name melde-ablauf-rolle
aws sqs delete-queue --queue-url $QUEUE_URL
aws sns delete-topic --topic-arn $TOPIC_ARN
```

## Mehr dazu
- [AWS: SNS aus Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/connect-sns.html)
- [AWS: SQS aus Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/connect-sqs.html)
- [SNS-Rechte](../../Policy/sqs-sns/sns-veroeffentlichen.md)
