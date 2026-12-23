[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# DynamoDB Streams aktivieren und an Lambda hängen

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, streams, stream, change data capture, new and old images, stream view type, latest stream arn, shard, get-records, lambda trigger, event source mapping, starting position

## Ziel
Jede Änderung an `Bestellungen` landet im Stream (neues und altes Bild des Items). Optional verarbeitet die Lambda `report-schreiber` die Änderungen.

## Voraussetzungen
- Tabelle `Bestellungen`, siehe [tabelle-mit-partition-sort-key-und-gsi.md](tabelle-mit-partition-sort-key-und-gsi.md).
- Für den Lambda-Teil: Funktion `report-schreiber` mit einer Rolle, die den Stream lesen darf (Policy unten).

## Schritte in der Konsole
1. DynamoDB → Tables → `Bestellungen` → Tab Exports and streams.
2. Abschnitt DynamoDB stream details → Turn on.
3. View type wählen: Key attributes only, New image, Old image oder **New and old images** → Turn on stream.
4. Lambda anhängen: Lambda → `report-schreiber` → Add trigger → DynamoDB → Tabelle `Bestellungen`, Starting position Latest → Add. Die Labels dieses Schritts habe ich nicht in der Doku nachgelesen.

## Schritte mit der CLI
```bash
TABLE=Bestellungen

# 1. Stream einschalten
aws dynamodb update-table --table-name $TABLE \
  --stream-specification StreamEnabled=true,StreamViewType=NEW_AND_OLD_IMAGES

# 2. Stream-ARN holen
STREAM_ARN=$(aws dynamodb describe-table --table-name $TABLE \
  --query 'Table.LatestStreamArn' --output text)
echo $STREAM_ARN

# 3. Testaenderung schreiben
aws dynamodb put-item --table-name $TABLE --item '{
  "kundeId":   {"S": "K-400"},
  "bestellId": {"S": "2026-12-04#B-3001"},
  "status":    {"S": "OFFEN"}
}'

# 4. Stream von Hand lesen (ersten Shard, von Anfang an)
SHARD_ID=$(aws dynamodbstreams describe-stream --stream-arn "$STREAM_ARN" \
  --query 'StreamDescription.Shards[0].ShardId' --output text)
ITER=$(aws dynamodbstreams get-shard-iterator --stream-arn "$STREAM_ARN" \
  --shard-id "$SHARD_ID" --shard-iterator-type TRIM_HORIZON \
  --query ShardIterator --output text)
aws dynamodbstreams get-records --shard-iterator "$ITER" \
  --query 'Records[].[eventName,dynamodb.Keys]'

# 5. Optional: Lambda anhaengen
aws lambda create-event-source-mapping \
  --function-name report-schreiber \
  --event-source-arn "$STREAM_ARN" \
  --starting-position LATEST \
  --batch-size 100
```

## Prüfen, ob es geht
```bash
aws dynamodb describe-table --table-name Bestellungen \
  --query 'Table.[StreamSpecification,LatestStreamArn]'
# erwartet: StreamEnabled true, StreamViewType NEW_AND_OLD_IMAGES, ARN .../stream/<zeitstempel>

aws lambda list-event-source-mappings --function-name report-schreiber \
  --query 'EventSourceMappings[].[EventSourceArn,State]' --output text
# erwartet: Stream-ARN und State Enabled
```
Nach einer Änderung an der Tabelle: Log-Gruppe der Lambda in CloudWatch ansehen.

## Typische Fehler
- ValidationException beim Einschalten → Tabelle hat schon einen Stream → mit `describe-table` prüfen. Laut Doku lässt sich der View type nicht ändern: Stream ausschalten (`StreamEnabled=false`) und neu einschalten.
- Lambda bekommt nach Aus- und Einschalten nichts mehr → beim Neueinschalten entsteht laut Doku ein neuer Stream mit neuer ARN → Event Source Mapping mit der neuen `LatestStreamArn` neu anlegen.
- `create-event-source-mapping` scheitert mit Berechtigungsfehler → Lambda-Rolle darf den Stream nicht lesen → Policy `lambda-dynamodb-stream` an die Rolle.
- `get-records` liefert leer → mit `LATEST` gestartet, oder die Änderung kam vor dem Einschalten → `TRIM_HORIZON` nehmen und nach dem Einschalten neu schreiben.
- Put ohne Änderung erzeugt keinen Eintrag → laut Doku schreibt ein Put/Update, das nichts ändert, keinen Stream-Record → echten Wert ändern.
- Alte Änderungen fehlen → Stream-Records leben laut Doku höchstens 24 Stunden.

## Aufräumen
```bash
UUID=$(aws lambda list-event-source-mappings --function-name report-schreiber \
  --query 'EventSourceMappings[0].UUID' --output text)
aws lambda delete-event-source-mapping --uuid "$UUID"
aws dynamodb update-table --table-name Bestellungen --stream-specification StreamEnabled=false
```
Die Daten bleiben nach dem Ausschalten noch 24 Stunden lesbar, löschen lassen sie sich laut Doku nicht von Hand.

## Passende Policys
- [../../Policy/lambda/lambda-dynamodb-stream.md](../../Policy/lambda/lambda-dynamodb-stream.md)
- [../../Policy/lambda/lambda-dynamodb.md](../../Policy/lambda/lambda-dynamodb.md)
- [../../Policy/dynamodb/dynamodb-voll-eine-tabelle.md](../../Policy/dynamodb/dynamodb-voll-eine-tabelle.md)
