[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda verarbeitet Nachrichten aus einer SQS-Queue (SQS-Trigger)

**Dienst:** Lambda, SQS · **Stichwörter:** lambda, sqs trigger, event source mapping, queue, batch size, visibility timeout, AWSLambdaSQSQueueExecutionRole, worker, nachrichten verarbeiten, ReportBatchItemFailures

## Ziel
Nachrichten aus der Queue `bestellungen-queue` werden automatisch an `report-schreiber` übergeben. Nach erfolgreichem Lauf löscht Lambda die Nachrichten selbst.

## Voraussetzungen
- Funktion existiert: [Funktion mit eigener Rolle erstellen](funktion-mit-eigener-rolle-erstellen.md).
- Queue existiert: [Queue mit Dead-Letter Queue](../sqs/queue-mit-dead-letter-queue.md). Queue und Funktion in derselben Region.
- **Visibility Timeout der Queue mindestens so gross wie das Timeout der Funktion.** AWS empfiehlt das Sechsfache des Funktions-Timeouts. Sonst lehnt Lambda das Anlegen des Triggers ab.

## Schritte in der Konsole
1. Rolle der Funktion um Leserechte für SQS ergänzen: Lambda → `report-schreiber` → **Configuration** → **Permissions** → auf den Rollennamen klicken → in IAM **Add permissions** → **Attach policies** → `AWSLambdaSQSQueueExecutionRole` → hinzufügen.
2. Zurück in Lambda → **Add trigger** → **SQS**.
3. **SQS queue** `bestellungen-queue` wählen, **Batch size** z. B. `10`.
4. **Add**.

## Schritte mit der CLI
```bash
FUNKTION=report-schreiber
ROLLE=report-schreiber-rolle

# 1. Rolle darf Nachrichten lesen und löschen
aws iam attach-role-policy \
  --role-name $ROLLE \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaSQSQueueExecutionRole

# 2. Queue-ARN holen
QUEUE_URL=$(aws sqs get-queue-url --queue-name bestellungen-queue --query QueueUrl --output text)
QUEUE_ARN=$(aws sqs get-queue-attributes --queue-url $QUEUE_URL \
  --attribute-names QueueArn --query Attributes.QueueArn --output text)

# 3. Visibility Timeout prüfen (muss >= Funktions-Timeout sein)
aws sqs get-queue-attributes --queue-url $QUEUE_URL --attribute-names VisibilityTimeout
aws lambda get-function-configuration --function-name $FUNKTION --query Timeout

# 4. Trigger anlegen (Event Source Mapping) und UUID merken
MAPPING_ID=$(aws lambda create-event-source-mapping \
  --function-name $FUNKTION \
  --event-source-arn $QUEUE_ARN \
  --batch-size 10 \
  --function-response-types ReportBatchItemFailures \
  --query UUID --output text)
echo $MAPPING_ID
```
`--function-response-types ReportBatchItemFailures` ist optional. Dann gehen nur die fehlgeschlagenen Nachrichten zurück in die Queue, nicht der ganze Batch. Der Code muss dafür `batchItemFailures` zurückgeben wie unten.

Code:
```python
import json


def lambda_handler(event, context):
    fehler = []
    for record in event["Records"]:
        try:
            inhalt = json.loads(record["body"])
            print("Bestellung:", inhalt)
        except Exception as e:
            print("Fehler bei", record["messageId"], e)
            fehler.append({"itemIdentifier": record["messageId"]})
    # Nur nötig mit ReportBatchItemFailures. Leere Liste = alles ok.
    return {"batchItemFailures": fehler}
```

## Prüfen, ob es geht
```bash
aws lambda list-event-source-mappings --function-name report-schreiber \
  --query 'EventSourceMappings[].{Status:State,Quelle:EventSourceArn}'
aws sqs send-message --queue-url $QUEUE_URL --message-body '{"bestellung": "A-100"}'
aws logs tail /aws/lambda/report-schreiber --since 5m
```
Erwartet: State `Enabled`, im Log `Bestellung: {'bestellung': 'A-100'}`. Die Queue ist danach leer (`ApproximateNumberOfMessages` = `0`).

## Typische Fehler
- Fehler beim Anlegen, Funktions-Timeout sei grösser als Visibility Timeout → Visibility Timeout der Queue erhöhen: [Nachrichten senden, empfangen, löschen](../sqs/nachrichten-senden-empfangen-loeschen.md).
- `... execution role does not have permissions to call ReceiveMessage on SQS` → `AWSLambdaSQSQueueExecutionRole` fehlt an der Rolle.
- Nachricht wird immer wieder verarbeitet → Funktion wirft einen Fehler, ganzer Batch geht zurück → Log lesen, Fehler beheben. Mit Dead-Letter Queue landet sie nach `maxReceiveCount` Versuchen dort.
- Verschlüsselte Queue mit eigenem KMS-Key → Rolle braucht zusätzlich `kms:Decrypt`.
- JSON im Body nicht lesbar → `record["body"]` ist ein String, erst `json.loads`.

## Aufräumen
```bash
aws lambda delete-event-source-mapping --uuid $MAPPING_ID
aws iam detach-role-policy --role-name report-schreiber-rolle \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaSQSQueueExecutionRole
```
UUID vergessen: `aws lambda list-event-source-mappings --function-name report-schreiber`. Zuerst Mapping, dann Queue und Funktion löschen.

## Passende Policys
- [Lambda mit SQS-Trigger](../../Policy/lambda/lambda-sqs-trigger.md)
- [Python: SQS verarbeiten](../../Policy/lambda/python-sqs-verarbeiten.md)
- [SQS senden und empfangen](../../Policy/sqs-sns/sqs-senden-empfangen.md)
