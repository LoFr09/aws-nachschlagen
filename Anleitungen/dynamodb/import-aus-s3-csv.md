[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# CSV aus S3 in eine neue Tabelle importieren

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, import from s3, csv, import-table, daten importieren, migration, neue tabelle, ItemValidationError, /aws-dynamodb/imports, header, trennzeichen

## Ziel
Eine CSV-Datei aus S3 wird zur Tabelle `BestellungenImport`. Der Import legt immer eine **neue** Tabelle an. In eine bestehende geht es nur per [Batch](batch-schreiben-aus-json-datei.md).

## Voraussetzungen
Bucket `firma-reports`. Reicht deine Rolle nicht, hänge diese Policy an:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["dynamodb:ImportTable", "dynamodb:DescribeImport"],
      "Resource": "arn:aws:dynamodb:eu-central-1:111122223333:table/BestellungenImport*"
    },
    { "Effect": "Allow", "Action": "dynamodb:ListImports", "Resource": "*" },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": ["arn:aws:s3:::firma-reports", "arn:aws:s3:::firma-reports/*"]
    },
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup", "logs:CreateLogStream", "logs:DescribeLogStreams",
        "logs:PutLogEvents", "logs:PutRetentionPolicy"
      ],
      "Resource": "arn:aws:logs:eu-central-1:111122223333:log-group:/aws-dynamodb/*"
    },
    { "Effect": "Allow", "Action": "logs:DescribeLogGroups", "Resource": "*" }
  ]
}
```

## Schritte in der Konsole
1. CSV in den Bucket hochladen, z. B. nach `import/`.
2. DynamoDB → links **Import from S3** → Knopf **Import from S3**.
3. S3-Pfad wählen, Format **CSV**, Trennzeichen Komma, Kopfzeile aus der Datei → **Next**.
4. Tabelle `BestellungenImport`, Partition key `kundeId`, Sort key `bestellId`, beide String → **Next**.
5. Kapazität **On-demand** → **Next** → **Import**.

## Schritte mit der CLI
```bash
BUCKET=firma-reports

# 1. CSV: erste Zeile = Namen, Schlüssel genau gleich geschrieben
cat > bestellungen.csv <<'EOF'
kundeId,bestellId,status,betrag
K-1,B-401,neu,49.90
K-1,B-402,bezahlt,120
K-2,B-403,neu,15.50
EOF
aws s3 cp bestellungen.csv s3://$BUCKET/import/bestellungen.csv

# 2. Neue Tabelle beschreiben, nur die Schlüssel
cat > tabelle.json <<'EOF'
{
  "TableName": "BestellungenImport",
  "AttributeDefinitions": [
    { "AttributeName": "kundeId", "AttributeType": "S" },
    { "AttributeName": "bestellId", "AttributeType": "S" }
  ],
  "KeySchema": [
    { "AttributeName": "kundeId", "KeyType": "HASH" },
    { "AttributeName": "bestellId", "KeyType": "RANGE" }
  ],
  "BillingMode": "PAY_PER_REQUEST"
}
EOF

# 3. Import starten und warten
IMPORT_ARN=$(aws dynamodb import-table \
  --s3-bucket-source S3Bucket=$BUCKET,S3KeyPrefix=import/bestellungen.csv \
  --input-format CSV \
  --table-creation-parameters file://tabelle.json \
  --query ImportTableDescription.ImportArn --output text)
aws dynamodb wait import-completed --import-arn $IMPORT_ARN    # wartet höchstens 20 Minuten
```
Semikolon als Trennzeichen: `--input-format-options '{"Csv":{"Delimiter":";"}}'` ergänzen.

## Prüfen, ob es geht
```bash
aws dynamodb describe-import --import-arn $IMPORT_ARN \
  --query 'ImportTableDescription.[ImportStatus,ProcessedItemCount,ImportedItemCount,ErrorCount]'
# erwartet: COMPLETED, 3, 3, 0

aws dynamodb scan --table-name BestellungenImport --query Count
# erwartet: 3
```

## Typische Fehler
- Status `FAILED` mit `ItemValidationError` → eine Zeile hat keinen Schlüssel oder der Spaltenname stimmt nicht (Gross/Klein). Details in der Log Group `/aws-dynamodb/imports`.
- Tabelle existiert schon → anderen Namen nehmen, der Import legt sie selbst an.
- `betrag` ist Text statt Zahl → bei CSV werden alle Spalten ausser den Schlüsseln zu Strings. Für Zahlen Format DynamoDB JSON nehmen.
- Weniger Items als Zeilen → gleiche Schlüssel überschreiben sich.
- Fremde Dateien im Import → `S3KeyPrefix` nimmt alles, was so beginnt. Eigenen Ordner nehmen.

## Aufräumen
```bash
aws dynamodb delete-table --table-name BestellungenImport
aws s3 rm s3://$BUCKET/import/bestellungen.csv
aws logs delete-log-group --log-group-name /aws-dynamodb/imports
```

## Mehr dazu
- [AWS: Import anfordern](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/S3DataImport.Requesting.html)
- [AWS: Formate für den Import](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/S3DataImport.Format.html)
