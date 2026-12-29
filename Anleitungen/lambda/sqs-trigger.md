[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda verarbeitet Nachrichten aus einer SQS-Queue (SQS-Trigger)

**Dienst:** Lambda, SQS · **Stichwörter:** lambda, sqs trigger, event source mapping, queue, batch size, visibility timeout, AWSLambdaSQSQueueExecutionRole, worker, nachrichten verarbeiten, ReportBatchItemFailures

## Ziel
Eine Queue ist eine Warteschlange für Nachrichten. Lambda holt sie ab und verarbeitet sie. Klappt es, löscht Lambda die Nachricht selbst.

## Voraussetzungen
- [Funktion `report-schreiber`](funktion-mit-eigener-rolle-erstellen.md) und [Queue `bestellungen-queue`](../sqs/queue-mit-dead-letter-queue.md), gleiche Region.
- Visibility Timeout der Queue (so lange ist eine Nachricht versteckt): sechsmal das Timeout der Funktion.

## Schritte in der Konsole
1. Lambda → `report-schreiber` → **Configuration** → **Permissions** → Rollennamen anklicken.
2. **Add permissions** → **Attach policies** → `AWSLambdaSQSQueueExecutionRole` hinzufügen.
3. Zurück zur Funktion → Tab **Code** → Code einfügen → **Deploy**:

```python
import json


def lambda_handler(event, context):
    for record in event["Records"]:
        inhalt = json.loads(record["body"])
        print("Bestellung:", inhalt)
```

4. **Add trigger** → **SQS** → `bestellungen-queue`.
5. **Batch size** (Nachrichten pro Aufruf) `10` → **Add**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Jede Nachricht einzeln | **Batch size** `1` |
| Nachricht ist normaler Text | `record["body"]` ohne `json.loads` |
| Höchstens 5 Aufrufe gleichzeitig | **Maximum concurrency** `5` |
| Nur kaputte Nachrichten wiederholen | `ReportBatchItemFailures`: [AWS-Anleitung](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html) |

## Prüfen
1. SQS → Queue → **Send and receive messages** → `{"bestellung": "A-100"}` senden.
2. Lambda → **Monitor** → **View CloudWatch logs**: Dort steht `Bestellung:`.

## Typische Fehler
- Trigger abgelehnt wegen Timeout → [Visibility Timeout erhöhen](../sqs/visibility-timeout-richtig-setzen.md).
- `does not have permissions to call ReceiveMessage` → Schritt 2 fehlt.
- Nachricht kommt immer wieder → Funktion wirft einen Fehler. Log lesen.
- Queue mit eigenem KMS-Key (Schlüssel) → Rolle braucht `kms:Decrypt`.

## Aufräumen
**Configuration** → **Triggers** → Trigger auswählen → **Delete**. Danach Queue und Funktion.

## Mehr dazu
[Lambda einfach erklärt](einfach-erklaert.md) · [Policy: SQS-Trigger](../../Policy/lambda/lambda-sqs-trigger.md) · [AWS: SQS-Trigger](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html)
