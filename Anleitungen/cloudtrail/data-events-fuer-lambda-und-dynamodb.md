[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Data Events für Lambda und DynamoDB

**Dienst:** CloudTrail, Lambda, DynamoDB · **Stichwörter:** data events, Invoke, PutItem, GetItem, DeleteItem, put-event-selectors, advanced event selectors, AWS::Lambda::Function, AWS::DynamoDB::Table, wer hat aufgerufen

## Ziel
Der Trail `konto-trail` zeichnet auf, wer die Funktion `report-schreiber` aufruft und wer Einträge in der Tabelle `bestellungen` liest oder ändert.

## Voraussetzungen
- Trail läuft: [Trail für alle Regionen](trail-fuer-alle-regionen.md).
- Funktion und Tabelle existieren.
- Data Events kosten extra, pro Event.

## Schritte in der Konsole
1. CloudTrail → **Trails** → `konto-trail`.
2. Bei **Data events** auf **Edit**.
3. **Resource type:** `Lambda`. **Log selector template:** **Custom**.
4. Feld **resources.ARN**, Operator **equals**, Wert = ARN der Funktion.
5. **Add data event type**.
6. **Resource type:** `DynamoDB`. **Log selector template:** **Custom**.
7. Feld **resources.ARN**, Operator **equals**, Wert = ARN der Tabelle.
8. **Save changes**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
TRAIL=konto-trail
FUNKTION_ARN=$(aws lambda get-function-configuration \
  --function-name report-schreiber --query FunctionArn --output text)
TABELLE_ARN=$(aws dynamodb describe-table \
  --table-name bestellungen --query Table.TableArn --output text)

# 1. Jetzige Einstellung sichern. put-event-selectors überschreibt alles,
#    auch bestehende S3-Data-Events. Diese unten mit eintragen.
aws cloudtrail get-event-selectors --trail-name $TRAIL > selectors-vorher.json

# 2. Management Events behalten, Lambda und DynamoDB dazu
cat > selectors.json <<EOF
[
  {
    "Name": "Management",
    "FieldSelectors": [
      { "Field": "eventCategory", "Equals": ["Management"] }
    ]
  },
  {
    "Name": "lambda-aufrufe",
    "FieldSelectors": [
      { "Field": "eventCategory", "Equals": ["Data"] },
      { "Field": "resources.type", "Equals": ["AWS::Lambda::Function"] },
      { "Field": "resources.ARN", "Equals": ["${FUNKTION_ARN}"] }
    ]
  },
  {
    "Name": "dynamodb-eintraege",
    "FieldSelectors": [
      { "Field": "eventCategory", "Equals": ["Data"] },
      { "Field": "resources.type", "Equals": ["AWS::DynamoDB::Table"] },
      { "Field": "resources.ARN", "Equals": ["${TABELLE_ARN}"] }
    ]
  }
]
EOF
aws cloudtrail put-event-selectors --trail-name $TRAIL \
  --advanced-event-selectors file://selectors.json
```

## Prüfen, ob es geht
```bash
# Zugriffe erzeugen
aws lambda invoke --function-name report-schreiber \
  --cli-binary-format raw-in-base64-out --payload '{}' antwort.json
aws dynamodb scan --table-name bestellungen --max-items 1 > /dev/null

# etwa 10 Minuten warten, dann die Logs von heute laden
KONTO=$(aws sts get-caller-identity --query Account --output text)
LOG_BUCKET=firma-audit-$KONTO
aws s3 sync s3://$LOG_BUCKET/AWSLogs/$KONTO/CloudTrail/$AWS_REGION/$(date -u +%Y/%m/%d)/ ./logs
zcat logs/*.json.gz | jq -r '.Records[] | select(.eventCategory=="Data")
  | [.eventTime, .eventSource, .eventName, .userIdentity.arn] | @tsv'
```
Erwartet: Zeilen mit `Invoke` und `Scan` und deinem Benutzer.

## Typische Fehler
- S3-Data-Events sind plötzlich weg → `put-event-selectors` ersetzt alles. Aus `selectors-vorher.json` übernehmen.
- `CreateTable` oder `UpdateFunctionCode` gesucht → das sind Management Events, die stehen in der [Event History](event-history-durchsuchen.md).
- Nichts aufgezeichnet → ARN mit Version oder falscher Region eingetragen.
- `zcat: no such file` → noch nichts geliefert oder nach UTC ist ein anderer Tag.

## Aufräumen
```bash
# Nur noch Management Events
aws cloudtrail put-event-selectors --trail-name $TRAIL --advanced-event-selectors \
  '[{"Name":"Management","FieldSelectors":[{"Field":"eventCategory","Equals":["Management"]}]}]'
rm -r logs antwort.json selectors.json
```

## Mehr dazu
- AWS: [Data Events aufzeichnen](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html), [Data Events filtern](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/filtering-data-events.html)
- [Data Events für S3](data-events-fuer-s3.md)
- [Logs mit Athena abfragen](logs-mit-athena-abfragen.md)
