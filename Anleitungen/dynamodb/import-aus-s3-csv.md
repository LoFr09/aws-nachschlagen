[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# CSV aus S3 in eine neue Tabelle importieren

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, import from s3, csv, import-table, daten importieren, migration, neue tabelle, ItemValidationError, /aws-dynamodb/imports, header, trennzeichen

## Ziel
Aus einer CSV-Datei (Tabelle als Text) in S3 wird eine **neue** DynamoDB-Tabelle. In eine bestehende geht es nur per [Batch](batch-schreiben-aus-json-datei.md).

## Voraussetzungen
- S3-Bucket, z. B. `firma-reports`.
- Datei `bestellungen.csv`. Erste Zeile sind die Namen:
```text
kundeId,bestellId,status,betrag
K-1,B-401,neu,49.90
K-1,B-402,bezahlt,120
```

## Schritte in der Konsole
1. S3 → `firma-reports` → Ordner `import` anlegen → CSV hochladen.
2. DynamoDB → links **Import from S3** → **Import from S3**.
3. Mit **Browse S3** die Datei wählen, Format **CSV**, Komma, Kopfzeile aus der Datei → **Next**.
4. Name `BestellungenImport`, Partition key `kundeId`, Sort key `bestellId`, beide String → **Next**.
5. Kapazität **On-demand** → **Next** → **Import**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Semikolon trennt | eigenes Trennzeichen `;` |
| Datei ist `.gz` | Kompression **GZIP** |
| `betrag` muss eine Zahl sein | Format **DynamoDB JSON** |
| ganzer Ordner | Pfad `s3://firma-reports/import/` |

## Prüfen
**Import from S3**: Status **Completed**, keine Fehler. In der Tabelle stehen so viele Einträge wie Zeilen.

## Typische Fehler
- `ItemValidationError` → Spaltenname anders als der Schlüssel (Gross und klein), oder Schlüssel leer. Details: Log Group `/aws-dynamodb/imports`.
- Tabelle existiert schon → anderen Namen nehmen.
- Weniger Einträge als Zeilen → gleiche Schlüssel überschreiben sich.
- `AccessDenied` → diese Policy an deine Rolle:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["dynamodb:ImportTable", "dynamodb:DescribeImport"],
      "Resource": "arn:aws:dynamodb:eu-central-1:111122223333:table/BestellungenImport*"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": ["arn:aws:s3:::firma-reports", "arn:aws:s3:::firma-reports/*"]
    },
    {
      "Effect": "Allow",
      "Action": ["logs:CreateLogGroup", "logs:CreateLogStream", "logs:DescribeLogStreams", "logs:PutLogEvents", "logs:PutRetentionPolicy"],
      "Resource": "arn:aws:logs:eu-central-1:111122223333:log-group:/aws-dynamodb/*"
    },
    { "Effect": "Allow", "Action": ["dynamodb:ListImports", "logs:DescribeLogGroups"], "Resource": "*" }
  ]
}
```

## Aufräumen
Tabelle, CSV und Log Group löschen. Tabelle und Datei kosten nach Grösse.

## Mehr dazu
[DynamoDB einfach erklärt](einfach-erklaert.md) · [AWS: Import](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/S3DataImport.Requesting.html) · [AWS: Formate](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/S3DataImport.Format.html)
