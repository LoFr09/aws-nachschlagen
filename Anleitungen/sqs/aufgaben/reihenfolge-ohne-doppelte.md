[Startseite](../../../README.md) · [SQS](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Nachrichten in fester Reihenfolge und ohne Doppelte (FIFO)

**Dienst:** SQS · **Stichwörter:** fifo queue, .fifo, reihenfolge, message group id, deduplication id, content based deduplication, genau einmal, doppelte nachricht

## Aufgabe

Buchungen eines Kontos müssen in der richtigen Reihenfolge verarbeitet werden. Schickt die Anwendung dieselbe Nachricht aus Versehen zweimal, darf sie nur einmal ankommen.

## Lösung

1. **SQS > Queue erstellen:** Typ **FIFO**. Der Name **muss** auf `.fifo` enden.
2. **Inhaltsbasierte Deduplizierung** einschalten. Dann erkennt SQS gleiche Texte selbst, innerhalb von 5 Minuten.
3. Beim Senden eine **Message Group ID** mitgeben, z. B. die Kontonummer. Die Reihenfolge gilt **pro Gruppe**. Verschiedene Konten laufen nebeneinander.

```bash
URL=$(aws sqs create-queue --queue-name buchungen.fifo \
  --attributes FifoQueue=true,ContentBasedDeduplication=true --query QueueUrl --output text)
aws sqs send-message --queue-url $URL --message-body "Einzahlung 100" --message-group-id konto-1
aws sqs send-message --queue-url $URL --message-body "Einzahlung 100" --message-group-id konto-1
aws sqs send-message --queue-url $URL --message-body "Auszahlung 30" --message-group-id konto-1
```

## Prüfen

```bash
aws sqs get-queue-attributes --queue-url $URL --attribute-names ApproximateNumberOfMessages
# erwartet: 2, die doppelte Einzahlung zählt nicht
```

## Wenn es nicht geht

- Fehler beim Senden → `--message-group-id` fehlt.
- Nächste Nachricht kommt nicht → die vorherige derselben Gruppe ist noch in Arbeit oder nicht gelöscht.
- Zweite echte Einzahlung über denselben Betrag verschwindet → gleicher Text gilt als doppelt. Eigene `--message-deduplication-id` mitgeben.
- Eine normale Queue lässt sich nicht in FIFO umwandeln → neu erstellen.

## Aufräumen

Queue löschen.
