[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda bei S3-Upload starten (S3-Trigger)

**Dienst:** Lambda, S3 · **Stichwörter:** lambda, s3 trigger, s3 event, upload, objectcreated, event notification, bucket notification, add-permission, resource-based policy, prefix, suffix, unquote_plus

## Ziel
Jedes Mal, wenn eine Datei in den Bucket `firma-reports` hochgeladen wird, läuft die Funktion `report-schreiber` und bekommt Bucket und Key im Event.

## Voraussetzungen
- Funktion existiert: [Funktion mit eigener Rolle erstellen](funktion-mit-eigener-rolle-erstellen.md).
- Bucket `firma-reports` existiert, in derselben Region wie die Funktion.
- Soll die Funktion die Datei lesen, braucht die Rolle `s3:GetObject` auf den Bucket.

## Schritte in der Konsole
1. Lambda → `report-schreiber` → im **Function overview** auf **Add trigger**.
2. Quelle **S3** wählen.
3. **Bucket** `firma-reports`.
4. **Event types**: **All object create events**.
5. Optional **Prefix** (z. B. `eingang/`) und **Suffix** (z. B. `.csv`).
6. Den Hinweis zu **Recursive invocation** anhaken (gleicher Bucket für Ein- und Ausgabe ist nicht empfohlen).
7. **Add**. Die Konsole setzt die Berechtigung für S3 auf der Funktion selbst.

## Schritte mit der CLI
```bash
REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
BUCKET=firma-reports
FUNKTION=report-schreiber

FUNKTION_ARN=$(aws lambda get-function-configuration \
  --function-name $FUNKTION --query FunctionArn --output text)

# 1. S3 darf die Funktion aufrufen (Resource-based Policy auf der Funktion)
aws lambda add-permission \
  --function-name $FUNKTION \
  --statement-id s3-firma-reports \
  --action lambda:InvokeFunction \
  --principal s3.amazonaws.com \
  --source-arn arn:aws:s3:::$BUCKET \
  --source-account $KONTO

# 2. Notification-Konfiguration für den Bucket
cat > benachrichtigung.json <<EOF
{
  "LambdaFunctionConfigurations": [
    {
      "Id": "report-bei-upload",
      "LambdaFunctionArn": "$FUNKTION_ARN",
      "Events": ["s3:ObjectCreated:*"],
      "Filter": {
        "Key": {
          "FilterRules": [
            { "Name": "prefix", "Value": "eingang/" },
            { "Name": "suffix", "Value": ".csv" }
          ]
        }
      }
    }
  ]
}
EOF
python3 -m json.tool benachrichtigung.json > /dev/null && echo "JSON ok"

# 3. Setzen. ACHTUNG: ersetzt die ganze bisherige Notification-Konfiguration des Buckets.
aws s3api put-bucket-notification-configuration \
  --bucket $BUCKET \
  --notification-configuration file://benachrichtigung.json
```
Ohne Filter: den ganzen Block `"Filter"` weglassen.

Code, der Bucket und Key aus dem Event liest:
```python
import json
import urllib.parse


def lambda_handler(event, context):
    for record in event["Records"]:
        bucket = record["s3"]["bucket"]["name"]
        # Keys kommen URL-codiert (Leerzeichen als +), darum unquote_plus
        key = urllib.parse.unquote_plus(record["s3"]["object"]["key"], encoding="utf-8")
        print("Neue Datei:", bucket, key)
    return {"verarbeitet": len(event["Records"])}
```

## Prüfen, ob es geht
```bash
aws s3api get-bucket-notification-configuration --bucket firma-reports
echo "test" > test.csv
aws s3 cp test.csv s3://firma-reports/eingang/test.csv
aws logs tail /aws/lambda/report-schreiber --since 5m
```
Erwartet: Im Log `Neue Datei: firma-reports eingang/test.csv`.

Berechtigung kontrollieren: `aws lambda get-policy --function-name report-schreiber` zeigt ein Statement mit `"Service": "s3.amazonaws.com"`.

## Typische Fehler
- `Unable to validate the following destination configurations` → S3 prüft beim Setzen alle Ziele: Berechtigung fehlt (Schritt 1 zuerst!) oder ein altes Ziel im Bucket existiert nicht mehr → `add-permission` ausführen bzw. altes Ziel aus der Konfiguration entfernen.
- Trigger feuert nicht → Prefix/Suffix passt nicht zum hochgeladenen Key, oder Bucket in anderer Region.
- Vorher eingerichtete Benachrichtigungen sind weg → `put-bucket-notification-configuration` ersetzt alles → vorher mit `get-bucket-notification-configuration` sichern und zusammenführen.
- Endlosschleife und hohe Kosten → Funktion schreibt in denselben Bucket, das löst wieder aus → Ausgabe in anderen Bucket oder anderen Prefix, der nicht im Filter ist.
- `NoSuchKey` beim Lesen → Key nicht mit `unquote_plus` decodiert.

## Aufräumen
```bash
# 1. Notification entfernen (leere Konfiguration)
aws s3api put-bucket-notification-configuration --bucket firma-reports --notification-configuration '{}'
# 2. Berechtigung entfernen
aws lambda remove-permission --function-name report-schreiber --statement-id s3-firma-reports
```
Danach Funktion und Bucket wie in ihren Anleitungen.

## Passende Policys
- [Lambda-Aufruf durch S3](../../Policy/lambda/lambda-aufruf-durch-s3.md)
- [Lambda liest S3](../../Policy/lambda/lambda-s3-lesen.md)
- [Lambda schreibt S3](../../Policy/lambda/lambda-s3-schreiben.md)
- [Python: S3 lesen](../../Policy/lambda/python-s3-get.md)
- [Python: S3 schreiben](../../Policy/lambda/python-s3-put.md)
