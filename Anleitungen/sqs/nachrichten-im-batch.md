[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Bis zu 10 Nachrichten auf einmal senden und löschen

**Dienst:** SQS · **Stichwörter:** sqs, batch, send-message-batch, delete-message-batch, SendMessageBatch, 10 nachrichten, durchsatz, weniger aufrufe, BatchRequestTooLong, TooManyEntriesInBatchRequest

## Ziel
Ein Batch ist ein Paket: bis zu 10 Nachrichten mit einem Aufruf senden oder löschen. Das spart Aufrufe und Geld.

Die Konsole kann das nicht. Du brauchst CloudShell (Eingabefenster im Browser) oder Code.

## Schritte in der Konsole
1. SQS → **Create queue** → **Standard**, Name `batch-queue` → **Create queue**.
2. Oben in der Leiste **CloudShell** öffnen.
3. Einfügen, sendet 10 Nachrichten:
   ```bash
   URL=$(aws sqs get-queue-url --queue-name batch-queue --query QueueUrl --output text)
   jq -n '[range(1;11) | {Id: "n\(.)", MessageBody: "bestellung-\(.)"}]' > senden.json
   aws sqs send-message-batch --queue-url "$URL" --entries file://senden.json
   ```
4. Einfügen, holt bis zu 10 ab und löscht sie zusammen:
   ```bash
   aws sqs receive-message --queue-url "$URL" --max-number-of-messages 10 --wait-time-seconds 20 > da.json
   jq '[.Messages[] | {Id: .MessageId, ReceiptHandle: .ReceiptHandle}]' da.json > weg.json
   aws sqs delete-message-batch --queue-url "$URL" --entries file://weg.json
   ```
5. Schritt 4 wiederholen, bis nichts mehr kommt. Ein Abruf kann weniger als 10 liefern.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Lambda soll Pakete bekommen | am Trigger **Batch size**, siehe [Lambda mit SQS](../lambda/sqs-trigger.md) |
| Python | `send_message_batch` und `delete_message_batch` |
| 25 Nachrichten | drei Pakete: 10, 10, 5 |

## Prüfen
Nach Schritt 3 stehen 10 Einträge unter `Successful`. Am Schluss zeigt die Queue 0 Nachrichten.

## Typische Fehler
- Mehr als 10 Einträge → abgelehnt, aufteilen.
- Einzelne fehlen → sie stehen in der Antwort unter `Failed`. Nochmals senden.
- `AccessDenied` → erlaube `sqs:SendMessage` und `sqs:DeleteMessage`. Ein eigenes Recht für Batch gibt es nicht.

## Aufräumen
Queue wählen → **Delete**.

## Mehr dazu
[SQS einfach erklärt](einfach-erklaert.md) · [Policy: senden und empfangen](../../Policy/sqs-sns/sqs-senden-empfangen.md) · [AWS: Batch-Aktionen](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-batch-api-actions.html)
