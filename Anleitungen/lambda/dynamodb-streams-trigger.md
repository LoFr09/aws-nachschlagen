[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda bei Änderungen in einer DynamoDB-Tabelle auslösen

**Dienst:** Lambda, DynamoDB · **Stichwörter:** lambda, dynamodb streams, trigger, event source mapping, AWSLambdaDynamoDBExecutionRole, NEW_AND_OLD_IMAGES, TRIM_HORIZON, LATEST, insert, modify, remove, GetRecords, batchItemFailures

## Ziel
Jede Änderung in der Tabelle `Bestellungen` ruft `report-schreiber` auf.

## Voraussetzungen
- Funktion existiert: [Funktion mit eigener Rolle erstellen](funktion-mit-eigener-rolle-erstellen.md).
- Tabelle existiert, in derselben Region: [Tabelle anlegen](../dynamodb/tabelle-mit-partition-sort-key-und-gsi.md).

## Schritte in der Konsole
1. DynamoDB → `Bestellungen` → **Exports and streams** → **DynamoDB stream details** → **Turn on**.
2. **New and old images** → **Turn on stream**.
3. Lambda → `report-schreiber` → **Configuration** → **Permissions** → Rollennamen anklicken.
4. **Add permissions** → **Attach policies** → `AWSLambdaDynamoDBExecutionRole` → hinzufügen.
5. Zurück zur Funktion → Tab **Code** → Code aus CLI-Schritt 3 einfügen → **Deploy**.
6. **Function overview** → **Add trigger** → **DynamoDB** → Tabelle `Bestellungen`.
7. **Starting position** **Trim horizon**.
8. Zusatzoptionen aufklappen → **Retry attempts** `3`, **Report batch item failures** anhaken → **Add**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
FUNKTION=report-schreiber
ROLLE=report-schreiber-rolle
TABELLE=Bestellungen

# 1. Stream einschalten (Fehler, wenn er schon an ist: weiter mit 2)
aws dynamodb update-table --table-name $TABELLE \
  --stream-specification StreamEnabled=true,StreamViewType=NEW_AND_OLD_IMAGES
aws dynamodb wait table-exists --table-name $TABELLE
STREAM_ARN=$(aws dynamodb describe-table --table-name $TABELLE \
  --query Table.LatestStreamArn --output text)

# 2. Rolle darf den Stream lesen
aws iam attach-role-policy --role-name $ROLLE \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaDynamoDBExecutionRole

# 3. Code
cat > lambda_function.py <<'EOF'
def lambda_handler(event, context):
    for record in event["Records"]:
        nummer = record["dynamodb"]["SequenceNumber"]
        try:
            print(record["eventName"], record["dynamodb"]["Keys"])
            print("neu:", record["dynamodb"].get("NewImage"))
            print("alt:", record["dynamodb"].get("OldImage"))
        except Exception as e:
            print("Fehler:", e)
            # Ab diesem Eintrag versucht Lambda es nochmals
            return {"batchItemFailures": [{"itemIdentifier": nummer}]}
    return {"batchItemFailures": []}
EOF
rm -f funktion.zip && zip funktion.zip lambda_function.py
aws lambda update-function-code --function-name $FUNKTION --zip-file fileb://funktion.zip
aws lambda wait function-updated-v2 --function-name $FUNKTION

# 4. Trigger anlegen. TRIM_HORIZON verpasst keine Änderung während des Anlegens.
MAPPING_ID=$(aws lambda create-event-source-mapping \
  --function-name $FUNKTION --event-source-arn $STREAM_ARN \
  --starting-position TRIM_HORIZON --batch-size 100 \
  --maximum-retry-attempts 3 \
  --function-response-types ReportBatchItemFailures \
  --query UUID --output text)
```
Ohne `--maximum-retry-attempts` blockiert ein kaputter Eintrag die folgenden bis zu 24 Stunden.

## Prüfen, ob es geht
```bash
aws lambda get-event-source-mapping --uuid $MAPPING_ID --query State
aws dynamodb put-item --table-name $TABELLE \
  --item '{"kundeId":{"S":"K-500"},"bestellId":{"S":"2026-12-23#B-1"},"status":{"S":"OFFEN"}}'
sleep 20
aws logs tail /aws/lambda/$FUNKTION --since 5m
```
Erwartet: `"Enabled"`, im Log `INSERT` mit `K-500`. Direkt nach dem Anlegen kann es einige Minuten dauern.

## Typische Fehler
- Anlegen scheitert, Rolle darf den Stream nicht lesen → `AWSLambdaDynamoDBExecutionRole` anhängen, 10 Sekunden warten, wiederholen.
- `NewImage` fehlt → View type `NEW_AND_OLD_IMAGES` nehmen. Bei `REMOVE` gibt es nur `OldImage`.
- Werte sehen aus wie `{"S": "OFFEN"}` → mit `["status"]["S"]` lesen.
- Endlosschleife → Funktion darf nicht in dieselbe Tabelle schreiben.
- Stream aus- und wieder eingeschaltet, nichts kommt → neue Stream-ARN, Trigger löschen und neu anlegen.

## Aufräumen
```bash
aws lambda delete-event-source-mapping --uuid $MAPPING_ID
aws dynamodb update-table --table-name $TABELLE --stream-specification StreamEnabled=false
aws dynamodb delete-item --table-name $TABELLE \
  --key '{"kundeId":{"S":"K-500"},"bestellId":{"S":"2026-12-23#B-1"}}'
aws iam detach-role-policy --role-name $ROLLE \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaDynamoDBExecutionRole
```

## Mehr dazu
- [AWS: Trigger für DynamoDB Streams](https://docs.aws.amazon.com/lambda/latest/dg/services-dynamodb-eventsourcemapping.html)
- [AWS: Parameter und Standardwerte](https://docs.aws.amazon.com/lambda/latest/dg/services-ddb-params.html)
- [Policy: Lambda mit DynamoDB Stream](../../Policy/lambda/lambda-dynamodb-stream.md)
