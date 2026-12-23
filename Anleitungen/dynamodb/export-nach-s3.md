[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Tabelle nach S3 exportieren

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, export to s3, export-table-to-point-in-time, daten exportieren, sicherung nach s3, json.gz, athena, incremental export, PointInTimeRecoveryUnavailableException, pitr

## Ziel
Der ganze Inhalt von `Bestellungen` liegt als komprimiertes JSON im Bucket. Die Tabelle läuft normal weiter.

## Voraussetzungen
- Tabelle `Bestellungen`: [tabelle-mit-partition-sort-key-und-gsi.md](tabelle-mit-partition-sort-key-und-gsi.md).
- Bucket `firma-reports`.
- Point-in-time recovery (PITR) ist Pflicht und kostet laufend.
- Reicht deine Rolle nicht, hänge diese Policy an:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:ExportTableToPointInTime", "dynamodb:DescribeExport",
        "dynamodb:DescribeTable", "dynamodb:UpdateContinuousBackups",
        "dynamodb:DescribeContinuousBackups"
      ],
      "Resource": [
        "arn:aws:dynamodb:eu-central-1:111122223333:table/Bestellungen",
        "arn:aws:dynamodb:eu-central-1:111122223333:table/Bestellungen/export/*"
      ]
    },
    { "Effect": "Allow", "Action": "s3:ListBucket", "Resource": "arn:aws:s3:::firma-reports" },
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject", "s3:PutObjectAcl", "s3:AbortMultipartUpload",
        "s3:GetObject", "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::firma-reports/export/*"
    }
  ]
}
```

## Schritte in der Konsole
1. DynamoDB → **Tables** → `Bestellungen` → Tab **Backups** → **Point-in-time recovery** → **Edit** → einschalten → **Save changes**.
2. Links **Exports to S3** → **Export to S3**.
3. Source table `Bestellungen`, Ziel `s3://firma-reports/export`.
4. **Full export**, aktueller Zeitpunkt, Format **DynamoDB JSON** → **Export**.

## Schritte mit der CLI
```bash
TABELLE=Bestellungen
BUCKET=firma-reports

# 1. PITR einschalten
aws dynamodb update-continuous-backups --table-name $TABELLE \
  --point-in-time-recovery-specification PointInTimeRecoveryEnabled=true

# 2. Export starten
TABLE_ARN=$(aws dynamodb describe-table --table-name $TABELLE \
  --query Table.TableArn --output text)
EXPORT_ARN=$(aws dynamodb export-table-to-point-in-time --table-arn $TABLE_ARN \
  --s3-bucket $BUCKET --s3-prefix export --export-format DYNAMODB_JSON \
  --query ExportDescription.ExportArn --output text)

# 3. Warten (einige Minuten)
aws dynamodb wait export-completed --export-arn $EXPORT_ARN
```

## Prüfen, ob es geht
```bash
aws dynamodb describe-export --export-arn $EXPORT_ARN \
  --query 'ExportDescription.[ExportStatus,ItemCount]'
# erwartet: COMPLETED und die Anzahl Items

EXPORT_ID=${EXPORT_ARN##*/}
aws s3 cp s3://$BUCKET/export/AWSDynamoDB/$EXPORT_ID/data/ daten/ --recursive
zcat daten/*.json.gz | head -3
# erwartet: Zeilen wie {"Item":{"kundeId":{"S":"K-1"}, ...}}
```

## Typische Fehler
- `PointInTimeRecoveryUnavailableException` → PITR ist aus, Schritt 1.
- `AccessDenied` auf S3 → Schreibrecht auf den Bucket fehlt. Der Export nutzt deine eigenen Rechte.
- CSV gewünscht → gibt es nicht, nur DynamoDB JSON oder Ion.
- Einzelne `data`-Dateien sind leer → normal, die Items sind auf mehrere Dateien verteilt.

## Aufräumen
```bash
aws s3 rm s3://$BUCKET/export/ --recursive
rm -r daten
# PITR nur ausschalten, wenn die Aufgabe es nicht verlangt
aws dynamodb update-continuous-backups --table-name $TABELLE \
  --point-in-time-recovery-specification PointInTimeRecoveryEnabled=false
```

## Mehr dazu
- [AWS: Export anfordern](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/S3DataExport_Requesting.html)
- [AWS: Aufbau des Exports](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/S3DataExport.Output.html)
- [Point-in-time recovery](point-in-time-recovery.md)
