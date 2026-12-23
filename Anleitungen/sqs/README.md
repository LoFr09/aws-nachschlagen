[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# SQS

Wofür: Warteschlange für Nachrichten.

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Nachrichten in fester Reihenfolge und ohne Doppelte (FIFO)](aufgaben/reihenfolge-ohne-doppelte.md) | fifo queue, .fifo, reihenfolge, message group id, deduplication id, content based deduplication, genau einmal, doppelte nachricht |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [SQS: Nachricht senden, empfangen, löschen und Visibility Timeout](nachrichten-senden-empfangen-loeschen.md) | sqs, send-message, receive-message, delete-message, receipt handle, visibility timeout, long polling, wait time, purge, nachricht löschen, queue leeren, change-message-visibility |
| [Standard-Queue mit Dead-Letter Queue (maxReceiveCount)](queue-mit-dead-letter-queue.md) | sqs, queue, standard queue, dead-letter queue, dlq, redrive policy, maxReceiveCount, deadLetterTargetArn, redrive, kaputte nachricht, retention, create-queue, set-queue-attributes |
