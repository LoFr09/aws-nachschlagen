[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Tabelle nach S3 exportieren

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, export to s3, export-table-to-point-in-time, daten exportieren, sicherung nach s3, json.gz, athena, incremental export, PointInTimeRecoveryUnavailableException, pitr

## Ziel
Eine Kopie aller Einträge liegt als Datei in S3, z. B. für Auswertungen. Die Tabelle läuft normal weiter.

## Voraussetzungen
[Tabelle `Bestellungen`](tabelle-mit-partition-sort-key-und-gsi.md) und S3-Bucket, z. B. `firma-reports`.

## Schritte in der Konsole
1. DynamoDB → **Tables** → `Bestellungen` → Reiter **Backups**.
2. **Point-in-time recovery (PITR)** → **Edit** → einschalten → **Save changes**. Ohne PITR geht kein Export.
3. Links **Exports to S3** → **Export to S3**.
4. Tabelle `Bestellungen`, Ziel `s3://firma-reports/export`.
5. **Full export**, aktueller Zeitpunkt, **DynamoDB JSON** → **Export**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nur Änderungen seit gestern | **Incremental export** (15 Minuten bis 24 Stunden) |
| Stand von gestern 18 Uhr | diesen Zeitpunkt wählen |
| CSV | gibt es nicht, nur DynamoDB JSON oder Ion |
| Bucket in anderem Konto | dort muss die Bucket Policy dich erlauben |

## Prüfen
1. **Exports to S3**: Status **Completed**. Dauert einige Minuten.
2. S3 → `export/AWSDynamoDB/…/data/`: Dateien mit `.json.gz`. Manche sind leer, das ist normal.

## Typische Fehler
- `PointInTimeRecoveryUnavailableException` → PITR ist aus, Schritt 2.
- `AccessDenied` → der Export nutzt **deine** Rechte. Diese Policy anhängen:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["dynamodb:ExportTableToPointInTime", "dynamodb:DescribeExport", "dynamodb:DescribeTable", "dynamodb:UpdateContinuousBackups", "dynamodb:DescribeContinuousBackups"],
      "Resource": [
        "arn:aws:dynamodb:eu-central-1:111122223333:table/Bestellungen",
        "arn:aws:dynamodb:eu-central-1:111122223333:table/Bestellungen/export/*"
      ]
    },
    { "Effect": "Allow", "Action": "s3:ListBucket", "Resource": "arn:aws:s3:::firma-reports" },
    {
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:PutObjectAcl", "s3:AbortMultipartUpload", "s3:GetObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::firma-reports/export/*"
    }
  ]
}
```

## Aufräumen
Ordner `export` im Bucket löschen. PITR ausschalten, wenn die Aufgabe es nicht verlangt. Beides kostet laufend.

## Mehr dazu
[DynamoDB einfach erklärt](einfach-erklaert.md) · [PITR](point-in-time-recovery.md) · [AWS: Export](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/S3DataExport_Requesting.html) · [AWS: Aufbau der Dateien](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/S3DataExport.Output.html)
