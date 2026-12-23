[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Standard-Queue mit Dead-Letter Queue (maxReceiveCount)

**Dienst:** SQS · **Stichwörter:** sqs, queue, standard queue, dead-letter queue, dlq, redrive policy, maxReceiveCount, deadLetterTargetArn, redrive, kaputte nachricht, retention, create-queue, set-queue-attributes

## Ziel
Queue `bestellungen-queue` anlegen. Nachrichten, die nach 3 Versuchen nicht verarbeitet sind, landen in der Dead-Letter Queue `bestellungen-dlq`.

## Voraussetzungen
Nichts. Die DLQ muss im selben Konto, in derselben Region und vom selben Typ sein (Standard zu Standard, FIFO zu FIFO). Darum legst du sie **zuerst** an.

## Schritte in der Konsole
1. SQS → **Create queue** → Type **Standard**, Name `bestellungen-dlq`. Retention period länger als bei der Haupt-Queue, z. B. 14 Tage → **Create queue**.
2. Wieder **Create queue** → Type **Standard**, Name `bestellungen-queue`.
3. Visibility timeout setzen (z. B. 60 Sekunden; mit Lambda-Trigger mindestens das Funktions-Timeout, empfohlen das Sechsfache).
4. Abschnitt **Dead-letter queue** → **Enabled** → Queue `bestellungen-dlq` wählen, **Maximum receives** `3`.
5. **Create queue**.

## Schritte mit der CLI
```bash
# 1. DLQ zuerst. Retention 14 Tage = 1209600 Sekunden.
DLQ_URL=$(aws sqs create-queue \
  --queue-name bestellungen-dlq \
  --attributes MessageRetentionPeriod=1209600 \
  --query QueueUrl --output text)
DLQ_ARN=$(aws sqs get-queue-attributes --queue-url $DLQ_URL \
  --attribute-names QueueArn --query Attributes.QueueArn --output text)
echo $DLQ_ARN

# 2. Attribute der Haupt-Queue als Datei.
#    RedrivePolicy ist ein JSON-STRING im JSON, darum die \" innen.
cat > queue-attribute.json <<EOF
{
  "VisibilityTimeout": "60",
  "RedrivePolicy": "{\"deadLetterTargetArn\":\"$DLQ_ARN\",\"maxReceiveCount\":\"3\"}"
}
EOF
python3 -m json.tool queue-attribute.json

# 3. Haupt-Queue mit diesen Attributen anlegen
QUEUE_URL=$(aws sqs create-queue \
  --queue-name bestellungen-queue \
  --attributes file://queue-attribute.json \
  --query QueueUrl --output text)
echo $QUEUE_URL
```
`python3 -m json.tool` zeigt die Datei formatiert. Steht dort im `RedrivePolicy`-String die echte ARN (nicht `$DLQ_ARN`), ist sie richtig.

Bestehende Queue nachträglich mit DLQ verbinden:
```bash
aws sqs set-queue-attributes --queue-url $QUEUE_URL --attributes file://queue-attribute.json
```

## Prüfen, ob es geht
```bash
aws sqs get-queue-attributes --queue-url $QUEUE_URL \
  --attribute-names RedrivePolicy VisibilityTimeout
```
Erwartet: `RedrivePolicy` mit `deadLetterTargetArn` = ARN von `bestellungen-dlq` und `maxReceiveCount` 3.

Funktionstest: Nachricht senden, 3-mal empfangen **ohne** zu löschen (jeweils Visibility Timeout abwarten). Beim nächsten Empfangsversuch liegt sie in der DLQ:
```bash
aws sqs send-message --queue-url $QUEUE_URL --message-body "kaputt"
# 3x: empfangen, nicht löschen, 60 s warten
aws sqs receive-message --queue-url $QUEUE_URL
aws sqs receive-message --queue-url $DLQ_URL
```
In der Konsole zeigt die DLQ unter **Monitoring** bzw. **Messages available** die Nachricht.

## Typische Fehler
- `InvalidParameterValue` beim Setzen der RedrivePolicy → RedrivePolicy als JSON-Objekt statt als String angegeben, oder DLQ-ARN falsch → Datei wie oben mit `\"` innen.
- Nachricht landet nie in der DLQ → Nachricht wird gelöscht (Verarbeitung erfolgreich) oder `maxReceiveCount` noch nicht überschritten.
- DLQ ist FIFO, Haupt-Queue Standard → geht nicht, Typen müssen gleich sein.
- Nachricht verschwindet aus der DLQ, bevor du sie ansiehst → Retention der DLQ zu kurz. Bei Standard-Queues zählt das Alter ab dem ersten Senden, nicht ab dem Verschieben → Retention der DLQ länger als die der Haupt-Queue.
- CloudWatch-Alarm auf die DLQ zeigt nichts → Metrik heisst `ApproximateNumberOfMessagesVisible` (Namespace `AWS/SQS`), nicht `ApproximateNumberOfMessages` (das ist das API-Attribut).

## Aufräumen
```bash
aws sqs delete-queue --queue-url $QUEUE_URL
aws sqs delete-queue --queue-url $DLQ_URL
```
Zuerst die Haupt-Queue (sie verweist auf die DLQ), dann die DLQ. Vorher Lambda-Trigger auf der Queue entfernen: [Lambda SQS-Trigger](../lambda/sqs-trigger.md).

## Passende Policys
- [SQS senden und empfangen](../../Policy/sqs-sns/sqs-senden-empfangen.md)
- [Lambda mit SQS-Trigger](../../Policy/lambda/lambda-sqs-trigger.md)
