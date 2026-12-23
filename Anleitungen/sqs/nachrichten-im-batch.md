[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Bis zu 10 Nachrichten auf einmal senden und löschen

**Dienst:** SQS · **Stichwörter:** sqs, batch, send-message-batch, delete-message-batch, SendMessageBatch, 10 nachrichten, durchsatz, weniger aufrufe, BatchRequestTooLong, TooManyEntriesInBatchRequest

## Ziel
10 Nachrichten mit einem Aufruf senden, empfangen und löschen.

## Voraussetzungen
`jq` ist installiert.

## Schritte in der Konsole
Nicht möglich, die SQS-Konsole kann keine Batch-Aktionen. Nimm die CLI.

## Schritte mit der CLI
```bash
# 1. Queue anlegen
QUEUE_URL=$(aws sqs create-queue --queue-name batch-queue --query QueueUrl --output text)

# 2. Datei mit 10 Einträgen bauen, jede Id nur einmal
jq -n '[range(1;11) | {Id: "n\(.)", MessageBody: "bestellung-\(.)"}]' > senden.json

# 3. Alle zusammen senden
aws sqs send-message-batch --queue-url "$QUEUE_URL" --entries file://senden.json \
  --query '{ok: length(Successful), fehler: Failed}'

# 4. Bis zu 10 empfangen
aws sqs receive-message --queue-url "$QUEUE_URL" \
  --max-number-of-messages 10 --wait-time-seconds 20 > empfangen.json
jq -r '.Messages[].Body' empfangen.json

# 5. Alle empfangenen zusammen löschen
jq '[.Messages[] | {Id: .MessageId, ReceiptHandle: .ReceiptHandle}]' empfangen.json > loeschen.json
aws sqs delete-message-batch --queue-url "$QUEUE_URL" --entries file://loeschen.json \
  --query '{ok: length(Successful), fehler: Failed}'
```
Ein Empfang kann weniger als 10 liefern. Schritte 4 und 5 wiederholen, bis nichts mehr kommt.

## Prüfen, ob es geht
Schritt 3 zeigt `"ok": 10` und `"fehler": null`. Nach dem letzten Löschen:
```bash
aws sqs get-queue-attributes --queue-url "$QUEUE_URL" \
  --attribute-names ApproximateNumberOfMessages ApproximateNumberOfMessagesNotVisible
```
Erwartet: beide Werte `0`.

## Typische Fehler
- Mehr als 10 Einträge → abgelehnt → in Zehnerblöcke teilen.
- Aufruf klappt, trotzdem fehlen Nachrichten → einzelne Einträge können scheitern → immer `Failed` prüfen und diese neu senden.
- `AccessDenied` → es gibt kein eigenes Batch-Recht → `sqs:SendMessage` und `sqs:DeleteMessage` erlauben.

## Aufräumen
```bash
aws sqs delete-queue --queue-url "$QUEUE_URL"
rm -f senden.json empfangen.json loeschen.json
```

## Mehr dazu
- [AWS: Batch-Aktionen](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-batch-api-actions.html)
- [Nachrichten senden, empfangen, löschen](nachrichten-senden-empfangen-loeschen.md)
- [Policy: SQS senden und empfangen](../../Policy/sqs-sns/sqs-senden-empfangen.md)
