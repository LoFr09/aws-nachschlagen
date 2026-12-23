[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Nachrichten aus der Dead-Letter Queue zurückschieben (Redrive)

**Dienst:** SQS · **Stichwörter:** sqs, dlq, redrive, start dlq redrive, start-message-move-task, list-message-move-tasks, zurückschieben, dead-letter queue leeren, StartMessageMoveTask

## Ziel
Der Fehler im Worker ist behoben. Die Nachrichten aus `bestellungen-dlq` gehen zurück in `bestellungen-queue`.

## Voraussetzungen
Zuerst die Ursache beheben, sonst landen die Nachrichten gleich wieder in der DLQ. Mit bestehenden Queues setzt du `DLQ_ARN`, `DLQ_URL` und `QUEUE_URL` selbst und beginnst bei Schritt 3.

## Schritte in der Konsole
1. SQS → `bestellungen-dlq` öffnen (die DLQ, nicht die Haupt-Queue).
2. **Start DLQ redrive**.
3. **Redrive to source queue(s)** wählen.
4. **System optimized** lassen. Bei schwachem Empfänger **Custom max velocity** wählen.
5. **Redrive messages**.

## Schritte mit der CLI
```bash
# 1. DLQ und Haupt-Queue anlegen (1 Versuch, danach DLQ)
DLQ_URL=$(aws sqs create-queue --queue-name bestellungen-dlq --query QueueUrl --output text)
DLQ_ARN=$(aws sqs get-queue-attributes --queue-url "$DLQ_URL" \
  --attribute-names QueueArn --query Attributes.QueueArn --output text)
cat > queue-attribute.json <<EOF
{ "RedrivePolicy": "{\"deadLetterTargetArn\":\"$DLQ_ARN\",\"maxReceiveCount\":\"1\"}" }
EOF
QUEUE_URL=$(aws sqs create-queue --queue-name bestellungen-queue \
  --attributes file://queue-attribute.json --query QueueUrl --output text)

# 2. Testnachricht in die DLQ bringen: empfangen, nicht löschen, nochmals empfangen
aws sqs send-message --queue-url "$QUEUE_URL" --message-body kaputt
aws sqs receive-message --queue-url "$QUEUE_URL" --wait-time-seconds 10 --visibility-timeout 1
sleep 3
aws sqs receive-message --queue-url "$QUEUE_URL" --wait-time-seconds 5

# 3. Redrive starten: ohne Ziel geht alles in die ursprüngliche Queue
aws sqs start-message-move-task --source-arn "$DLQ_ARN"
```
Eine Rolle, die das ausführt, braucht:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "sqs:StartMessageMoveTask",
        "sqs:CancelMessageMoveTask",
        "sqs:ListMessageMoveTasks",
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:GetQueueAttributes",
        "sqs:ListDeadLetterSourceQueues"
      ],
      "Resource": "arn:aws:sqs:eu-central-1:111122223333:bestellungen-dlq"
    },
    {
      "Effect": "Allow",
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:eu-central-1:111122223333:bestellungen-queue"
    }
  ]
}
```

## Prüfen, ob es geht
```bash
sleep 10
aws sqs list-message-move-tasks --source-arn "$DLQ_ARN" --query 'Results[0].Status'
aws sqs get-queue-attributes --queue-url "$DLQ_URL" --attribute-names ApproximateNumberOfMessages
aws sqs receive-message --queue-url "$QUEUE_URL" --wait-time-seconds 10 --query 'Messages[0].Body'
```
Erwartet: Status `COMPLETED` (bei `RUNNING` nochmals abfragen), DLQ zeigt `0`, in der Haupt-Queue liegt `"kaputt"`.

## Typische Fehler
- Redrive startet nicht → die Queue ist keine DLQ einer anderen SQS-Queue → bei DLQs von SNS oder Lambda die Nachrichten selbst lesen und neu senden.
- Task steht auf `FAILED` → Rechte fehlen → Policy oben prüfen, bei KMS zusätzlich `kms:Decrypt` und `kms:GenerateDataKey`.
- Nachrichten sind sofort wieder in der DLQ → Ursache nicht behoben oder `maxReceiveCount` zu tief.

## Aufräumen
```bash
aws sqs delete-queue --queue-url "$QUEUE_URL"
aws sqs delete-queue --queue-url "$DLQ_URL"
rm -f queue-attribute.json
```

## Mehr dazu
- [AWS: DLQ-Redrive](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-configure-dead-letter-queue-redrive.html)
- [Queue mit Dead-Letter Queue](queue-mit-dead-letter-queue.md)
- [Alarm auf Queue-Länge](alarm-auf-queue-laenge.md)
