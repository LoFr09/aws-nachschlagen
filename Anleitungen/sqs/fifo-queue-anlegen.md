[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# FIFO-Queue anlegen: Reihenfolge und keine Duplikate

**Dienst:** SQS · **Stichwörter:** sqs, fifo, .fifo, reihenfolge, duplikate, message group id, deduplication id, content-based deduplication, exactly-once, MissingParameter

## Ziel
Queue `bestellungen.fifo` liefert Nachrichten in der Sendereihenfolge und ohne Duplikate.

## Voraussetzungen
Keine. Eine Standard-Queue lässt sich nicht in FIFO umwandeln, du legst sie neu an.

## Schritte in der Konsole
1. SQS → **Create queue**.
2. Type **FIFO** wählen.
3. Name `bestellungen.fifo` eingeben. Die Endung `.fifo` ist Pflicht.
4. **Content-based deduplication** einschalten, dann musst du keine Deduplication ID mitgeben.
5. **Create queue**.
6. **Send and receive messages** → Message body und **Message group ID** `kunde-1` → **Send message**.

## Schritte mit der CLI
```bash
# 1. Queue anlegen
QUEUE_URL=$(aws sqs create-queue \
  --queue-name bestellungen.fifo \
  --attributes FifoQueue=true,ContentBasedDeduplication=true \
  --query QueueUrl --output text)

# 2. Drei Nachrichten in derselben Gruppe senden
for i in 1 2 3; do
  aws sqs send-message --queue-url "$QUEUE_URL" \
    --message-group-id kunde-1 --message-body "schritt-$i"
done

# 3. Nachricht 1 nochmals senden (Duplikat)
aws sqs send-message --queue-url "$QUEUE_URL" \
  --message-group-id kunde-1 --message-body "schritt-1"
```
Gleiche Message Group ID = feste Reihenfolge. Verschiedene IDs (z. B. pro Kunde) = parallele Verarbeitung.

## Prüfen, ob es geht
```bash
aws sqs receive-message --queue-url "$QUEUE_URL" \
  --max-number-of-messages 10 --wait-time-seconds 10 \
  --query 'Messages[].Body'
```
Erwartet: `schritt-1`, `schritt-2`, `schritt-3` in dieser Reihenfolge, `schritt-1` nur einmal.

## Typische Fehler
- Name wird abgelehnt → Endung `.fifo` fehlt.
- Senden schlägt fehl → `--message-group-id` fehlt.
- Senden verlangt eine Deduplication ID → Content-based deduplication ist aus → einschalten oder `--message-deduplication-id` mitgeben.
- Zweite Nachricht mit gleichem Text kommt nicht an → gleicher Body innert 5 Minuten gilt als Duplikat → eigene Deduplication ID setzen.
- Zweites `receive-message` ist leer → die Gruppe ist gesperrt, bis die ersten Nachrichten gelöscht oder wieder sichtbar sind.

## Aufräumen
```bash
aws sqs delete-queue --queue-url "$QUEUE_URL"
```

## Mehr dazu
- [AWS: FIFO-Queue anlegen](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/creating-sqs-fifo-queues.html)
- [AWS: Zustelllogik von FIFO](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-understanding-logic.html)
- [FIFO-Topic mit FIFO-Queue](../sns/fifo-topic-mit-fifo-queue.md)
- [Queue mit Dead-Letter Queue](queue-mit-dead-letter-queue.md)
