[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# SQS: Nachricht senden, empfangen, löschen und Visibility Timeout

**Dienst:** SQS · **Stichwörter:** sqs, send-message, receive-message, delete-message, receipt handle, visibility timeout, long polling, wait time, purge, nachricht löschen, queue leeren, change-message-visibility

## Ziel
Mit der CLI eine Nachricht in `bestellungen-queue` schreiben, abholen und löschen. Verstehen, wie das Visibility Timeout wirkt.

## Voraussetzungen
Queue existiert: [Queue mit Dead-Letter Queue](queue-mit-dead-letter-queue.md).

So funktioniert es: Beim Empfangen wird die Nachricht **nicht** gelöscht, sondern nur für die Dauer des Visibility Timeouts versteckt. Wer sie verarbeitet hat, muss sie mit dem **Receipt Handle** löschen. Sonst taucht sie nach Ablauf wieder auf und zählt einen Empfang mehr (wichtig für die DLQ).

## Schritte in der Konsole
1. SQS → `bestellungen-queue` → **Send and receive messages**.
2. Message body eintragen, z. B. `{"bestellung": "A-100"}` → **Send message**.
3. Unten **Poll for messages**. Nachricht anklicken zeigt Body und Details.
4. Nachricht anhaken → **Delete**.
5. Visibility Timeout ändern: Queue → **Edit** → **Visibility timeout** → **Save**.
6. Alle Nachrichten löschen: Queue → **Purge**.

## Schritte mit der CLI
```bash
QUEUE_URL=$(aws sqs get-queue-url --queue-name bestellungen-queue --query QueueUrl --output text)

# 1. Senden
aws sqs send-message \
  --queue-url $QUEUE_URL \
  --message-body '{"bestellung": "A-100", "menge": 3}'

# 2. Empfangen (bis 20 s auf eine Nachricht warten = Long Polling; 1 bis 10 Nachrichten pro Aufruf)
aws sqs receive-message \
  --queue-url $QUEUE_URL \
  --max-number-of-messages 1 \
  --wait-time-seconds 20

# 3. Receipt Handle in Variable speichern und damit löschen
HANDLE=$(aws sqs receive-message --queue-url $QUEUE_URL \
  --wait-time-seconds 20 \
  --query 'Messages[0].ReceiptHandle' --output text)
aws sqs delete-message --queue-url $QUEUE_URL --receipt-handle "$HANDLE"

# 4. Visibility Timeout der Queue setzen (Sekunden)
aws sqs set-queue-attributes \
  --queue-url $QUEUE_URL \
  --attributes VisibilityTimeout=60

# 5. Nur für einen Empfang ein anderes Visibility Timeout
aws sqs receive-message --queue-url $QUEUE_URL --visibility-timeout 120

# 6. Einer schon empfangenen Nachricht mehr Zeit geben
aws sqs change-message-visibility \
  --queue-url $QUEUE_URL \
  --receipt-handle "$HANDLE" \
  --visibility-timeout 300

# 7. Queue komplett leeren (nicht rückgängig zu machen)
aws sqs purge-queue --queue-url $QUEUE_URL
```

## Prüfen, ob es geht
```bash
aws sqs get-queue-attributes --queue-url $QUEUE_URL \
  --attribute-names ApproximateNumberOfMessages ApproximateNumberOfMessagesNotVisible VisibilityTimeout
```
Nach dem Senden: `ApproximateNumberOfMessages` = `1`. Nach dem Empfangen ohne Löschen: `ApproximateNumberOfMessagesNotVisible` = `1`. Nach dem Löschen: beide `0`. Die Werte sind ungefähr und können kurz verzögert sein.

## Typische Fehler
- Nachricht ist nach dem Empfangen «weg», kommt aber später wieder → nicht gelöscht, Visibility Timeout abgelaufen → nach Verarbeitung `delete-message`.
- Fehlermeldung zum Receipt Handle beim Löschen → Handle unvollständig kopiert oder von einem älteren Empfang → frisch empfangen, Handle in Variable mit Anführungszeichen verwenden.
- `receive-message` gibt nichts zurück, obwohl Nachrichten da sind → sie sind gerade unsichtbar (`NotVisible`), oder Short Polling hat sie nicht erwischt → `--wait-time-seconds 20`.
- Nachricht wird doppelt verarbeitet → Verarbeitung dauert länger als das Visibility Timeout → Timeout erhöhen.
- Nach `purge-queue` tauchen noch Nachrichten auf oder neue verschwinden → das Löschen dauert bis zu 60 Sekunden → 60 Sekunden warten, bevor du neu sendest.

## Aufräumen
Nachrichten löschen oder `purge-queue`. Die Queue selbst: siehe [Queue mit Dead-Letter Queue](queue-mit-dead-letter-queue.md).

## Passende Policys
- [SQS senden und empfangen](../../Policy/sqs-sns/sqs-senden-empfangen.md)
- [Python: SQS verarbeiten](../../Policy/lambda/python-sqs-verarbeiten.md)
