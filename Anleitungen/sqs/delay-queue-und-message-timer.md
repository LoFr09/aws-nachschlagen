[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Nachrichten verzögert zustellen: Delay Queue und Message Timer

**Dienst:** SQS · **Stichwörter:** sqs, delay queue, message timer, DelaySeconds, delivery delay, verzögert, später zustellen, 15 minuten, ApproximateNumberOfMessagesDelayed

## Ziel
Neue Nachrichten sind erst nach einer Wartezeit sichtbar: für die ganze Queue (Delay Queue) oder für eine Nachricht (Message Timer).

## Voraussetzungen
Keine. Maximum sind 15 Minuten. Für längere Zeiten nimm den [EventBridge Scheduler](../eventbridge/scheduler-einmal-mit-zeitzone.md).

## Schritte in der Konsole
1. SQS → **Create queue** → **Standard**, Name `erinnerung-queue`.
2. **Delivery delay** auf `60` Sekunden setzen.
3. **Create queue**.
4. Einzelne Nachricht: **Send and receive messages** → **Delivery delay** bei der Nachricht setzen → **Send message**.

## Schritte mit der CLI
```bash
# 1. Queue mit 60 s Verzögerung für alle Nachrichten
QUEUE_URL=$(aws sqs create-queue --queue-name erinnerung-queue \
  --attributes DelaySeconds=60 --query QueueUrl --output text)

# 2. Nachricht mit dem Wert der Queue (60 s)
aws sqs send-message --queue-url "$QUEUE_URL" --message-body "nach-60s"

# 3. Nachricht mit eigenem Wert, übersteuert die Queue (10 s)
aws sqs send-message --queue-url "$QUEUE_URL" --message-body "nach-10s" --delay-seconds 10
```

## Prüfen, ob es geht
Gleich nach dem Senden:
```bash
aws sqs get-queue-attributes --queue-url "$QUEUE_URL" \
  --attribute-names ApproximateNumberOfMessagesDelayed
aws sqs receive-message --queue-url "$QUEUE_URL" --wait-time-seconds 20 --query 'Messages[].Body'
```
Erwartet: bis zu `2` verzögerte Nachrichten, dann nach rund 10 Sekunden `nach-10s`. `nach-60s` kommt erst nach einer Minute.

## Typische Fehler
- `--delay-seconds` geht bei FIFO nicht → FIFO kennt keine Verzögerung pro Nachricht → `DelaySeconds` an der Queue setzen.

## Aufräumen
```bash
aws sqs delete-queue --queue-url "$QUEUE_URL"
```

## Mehr dazu
- [AWS: Delay Queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-delay-queues.html)
- [AWS: Message Timers](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-message-timers.html)
- [Visibility Timeout](visibility-timeout-richtig-setzen.md)
