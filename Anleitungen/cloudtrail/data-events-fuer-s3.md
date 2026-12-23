[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Data Events für S3: wer hat welche Datei gelesen oder gelöscht?

**Dienst:** CloudTrail, S3 · **Stichwörter:** data events, datenereignisse, GetObject, PutObject, DeleteObject, put-event-selectors, advanced event selectors, objektzugriff, resources.ARN, wer hat datei gelöscht

## Ziel
Der Trail `konto-trail` zeichnet jeden Zugriff auf Objekte im Bucket `firma-reports` auf.

## Voraussetzungen
- Trail läuft: [Trail für alle Regionen](trail-fuer-alle-regionen.md).
- Bucket `firma-reports` existiert. Es ist **nicht** der Bucket, in den der Trail schreibt.
- Data Events kosten extra, pro Event. Darum nur einen Bucket aufzeichnen.

## Schritte in der Konsole
1. CloudTrail → **Trails** → `konto-trail`.
2. Bei **Data events** auf **Edit**.
3. **Resource type:** `S3`.
4. **Log selector template:** **Custom**.
5. **Selector name:** `reports-objekte`.
6. Feld **resources.ARN**, Operator **starts with**, Wert `arn:aws:s3:::firma-reports/` (mit `/` am Ende).
7. **Save changes**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
TRAIL=konto-trail
DATEN_BUCKET=firma-reports

# 1. Jetzige Einstellung sichern. put-event-selectors überschreibt alles.
aws cloudtrail get-event-selectors --trail-name $TRAIL > selectors-vorher.json

# 2. Management Events behalten, S3 dazu
cat > selectors.json <<EOF
[
  {
    "Name": "Management",
    "FieldSelectors": [
      { "Field": "eventCategory", "Equals": ["Management"] }
    ]
  },
  {
    "Name": "reports-objekte",
    "FieldSelectors": [
      { "Field": "eventCategory", "Equals": ["Data"] },
      { "Field": "resources.type", "Equals": ["AWS::S3::Object"] },
      { "Field": "resources.ARN", "StartsWith": ["arn:aws:s3:::${DATEN_BUCKET}/"] }
    ]
  }
]
EOF
aws cloudtrail put-event-selectors --trail-name $TRAIL \
  --advanced-event-selectors file://selectors.json
```
Nur Löschen und Schreiben aufzeichnen: im zweiten Block `{ "Field": "readOnly", "Equals": ["false"] }` ergänzen.

## Prüfen, ob es geht
```bash
# Zugriff erzeugen
echo test > probe.txt
aws s3 cp probe.txt s3://$DATEN_BUCKET/probe.txt
aws s3 rm s3://$DATEN_BUCKET/probe.txt

# etwa 10 Minuten warten, dann die Logs von heute laden
KONTO=$(aws sts get-caller-identity --query Account --output text)
LOG_BUCKET=firma-audit-$KONTO
aws s3 sync s3://$LOG_BUCKET/AWSLogs/$KONTO/CloudTrail/$AWS_REGION/$(date -u +%Y/%m/%d)/ ./logs
zcat logs/*.json.gz | jq -r '.Records[]
  | select(.eventSource=="s3.amazonaws.com" and .eventCategory=="Data")
  | [.eventTime, .eventName, .userIdentity.arn, .requestParameters.key] | @tsv'
```
Erwartet: `PutObject` und `DeleteObject` für `probe.txt` mit deinem Benutzer.

## Typische Fehler
- Event fehlt in der Event History → Data Events stehen nur in den Trail-Logs.
- Management Events sind weg → der Block `Management` fehlte in `selectors.json`.
- Nichts aufgezeichnet → `/` am Ende der ARN fehlt oder `Equals` statt `StartsWith`.
- Sehr viele Logs und Kosten → Log-Bucket oder alle Buckets mit aufgezeichnet.

## Aufräumen
```bash
# Nur noch Management Events
aws cloudtrail put-event-selectors --trail-name $TRAIL --advanced-event-selectors \
  '[{"Name":"Management","FieldSelectors":[{"Field":"eventCategory","Equals":["Management"]}]}]'
rm -r logs probe.txt selectors.json
```

## Mehr dazu
- AWS: [Data Events aufzeichnen](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)
- [Data Events für Lambda und DynamoDB](data-events-fuer-lambda-und-dynamodb.md)
- [Logs mit jq lesen](log-datei-aus-s3-lesen-mit-jq.md)
