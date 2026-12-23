[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Regel mit Dead-Letter-Queue und Retry

**Dienst:** EventBridge, SQS · **Stichwörter:** eventbridge, dlq, dead letter queue, retry, wiederholen, maximumretryattempts, maximumeventageinseconds, NO_PERMISSIONS, verlorene events, failedinvocations, zustellung fehlgeschlagen

## Ziel
Events, die nicht zugestellt werden können, landen in der Queue `regel-dlq` statt verloren zu gehen.

## Voraussetzungen
Keine.

## Schritte in der Konsole
1. **SQS → Create queue**: zwei Queues vom Typ **Standard**, `bestell-ziel` und `regel-dlq`.
2. **EventBridge → Event buses → default → Rules → Create rule → Advanced Builder**, Name `bestellung-mit-dlq` → **Next**.
3. **Custom pattern (JSON editor)**, Inhalt von `pattern.json` (unten) einfügen → **Next**.
4. **AWS service → SQS queue** → `bestell-ziel`.
5. **Additional settings → Retry policy**: Maximum age 1 Stunde, Retry attempts 5.
6. **Dead-letter queue → Select an Amazon SQS queue in the current AWS account** → `regel-dlq` → **Next** bis **Create rule**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. Queues
ZIEL_URL=$(aws sqs create-queue --queue-name bestell-ziel --query QueueUrl --output text)
DLQ_URL=$(aws sqs create-queue --queue-name regel-dlq --query QueueUrl --output text)

# 2. Regel darf in die DLQ schreiben
cat > policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "events.amazonaws.com" },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:eu-central-1:$KONTO:regel-dlq",
      "Condition": {
        "ArnEquals": { "aws:SourceArn": "arn:aws:events:eu-central-1:$KONTO:rule/bestellung-mit-dlq" }
      }
    }
  ]
}
EOF
python3 -c 'import json; print(json.dumps({"Policy": open("policy.json").read()}))' > attribute.json
aws sqs set-queue-attributes --queue-url $DLQ_URL --attributes file://attribute.json

# 3. Regel
cat > pattern.json <<'EOF'
{
  "source": ["firma.webshop"],
  "detail-type": ["Bestellung erstellt"]
}
EOF
aws events put-rule --name bestellung-mit-dlq --event-pattern file://pattern.json

# 4. Ziel mit Retry und DLQ
cat > ziel.json <<EOF
[
  {
    "Id": "1",
    "Arn": "arn:aws:sqs:eu-central-1:$KONTO:bestell-ziel",
    "RetryPolicy": {
      "MaximumRetryAttempts": 5,
      "MaximumEventAgeInSeconds": 3600
    },
    "DeadLetterConfig": {
      "Arn": "arn:aws:sqs:eu-central-1:$KONTO:regel-dlq"
    }
  }
]
EOF
aws events put-targets --rule bestellung-mit-dlq --targets file://ziel.json
```

## Prüfen, ob es geht
Die Regel darf noch nicht in `bestell-ziel` schreiben, das Event landet in der DLQ. Mit der Konsole angelegt ist das Recht schon da, dann kommt es direkt in `bestell-ziel` an.
```bash
cat > ereignis.json <<'EOF'
[
  {
    "Source": "firma.webshop",
    "DetailType": "Bestellung erstellt",
    "Detail": "{\"id\": \"A-100\", \"betrag\": 250}"
  }
]
EOF
aws events put-events --entries file://ereignis.json
sleep 15
aws sqs receive-message --queue-url $DLQ_URL --wait-time-seconds 10 --message-attribute-names All
```
Erwartet: das Event, bei den Attributen `ERROR_CODE` = `NO_PERMISSIONS`.

Jetzt das Recht geben und nochmals senden:
```bash
sed -i 's/:regel-dlq"/:bestell-ziel"/' policy.json   # gleiche Policy, andere Queue
python3 -c 'import json; print(json.dumps({"Policy": open("policy.json").read()}))' > attribute.json
aws sqs set-queue-attributes --queue-url $ZIEL_URL --attributes file://attribute.json
sleep 10
aws events put-events --entries file://ereignis.json
aws sqs receive-message --queue-url $ZIEL_URL --wait-time-seconds 20 --query 'Messages[0].Body'
```
Erwartet: das Event in `bestell-ziel`.

## Typische Fehler
- DLQ bleibt leer, Event weg → Queue Policy der DLQ fehlt oder die Regel-ARN darin ist falsch.
- DLQ abgelehnt → muss Typ **Standard** sein und in derselben Region liegen.
- Kein Retry sichtbar → fehlende Rechte oder fehlendes Ziel gehen ohne Retry direkt in die DLQ.
- Queue mit eigenem KMS Key → Key Policy braucht `kms:Decrypt` und `kms:GenerateDataKey` für `events.amazonaws.com`.

## Aufräumen
```bash
aws events remove-targets --rule bestellung-mit-dlq --ids 1
aws events delete-rule --name bestellung-mit-dlq
aws sqs delete-queue --queue-url $ZIEL_URL
aws sqs delete-queue --queue-url $DLQ_URL
```

## Mehr dazu
- [AWS: DLQ für Regeln](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rule-dlq.html)
- [AWS: Retry](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rule-retry-policy.html)
- [Queue mit Dead-Letter-Queue](../sqs/queue-mit-dead-letter-queue.md)
