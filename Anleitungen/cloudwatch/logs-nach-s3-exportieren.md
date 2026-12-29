[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Logs einmalig nach S3 exportieren

**Dienst:** CloudWatch Logs, S3 · **Stichwörter:** export task, create-export-task, logs archivieren, s3 export, bucket policy, GetBucketAcl failed, PutObject call on the given bucket failed, millisekunden

## Ziel
Logs aus CloudWatch einmalig als Dateien in einen S3-Bucket (Speicher) kopieren.

## Voraussetzungen
Log Group `/firma/app` mit Einträgen. Der Bucket muss in **derselben Region** liegen.

## Schritte in der Konsole
1. S3 → **Create bucket** → Name `firma-log-export-111122223333` → **Create bucket**.
2. Bucket öffnen → **Permissions** → **Bucket policy** → **Edit**.
3. Policy einfügen, Bucket, Konto und Region anpassen → **Save changes**:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Principal": { "Service": "logs.eu-central-1.amazonaws.com" },
         "Action": "s3:GetBucketAcl",
         "Resource": "arn:aws:s3:::firma-log-export-111122223333",
         "Condition": {
           "StringEquals": { "aws:SourceAccount": "111122223333" },
           "ArnLike": { "aws:SourceArn": "arn:aws:logs:eu-central-1:111122223333:log-group:*" }
         }
       },
       {
         "Effect": "Allow",
         "Principal": { "Service": "logs.eu-central-1.amazonaws.com" },
         "Action": "s3:PutObject",
         "Resource": "arn:aws:s3:::firma-log-export-111122223333/*",
         "Condition": {
           "StringEquals": {
             "s3:x-amz-acl": "bucket-owner-full-control",
             "aws:SourceAccount": "111122223333"
           },
           "ArnLike": { "aws:SourceArn": "arn:aws:logs:eu-central-1:111122223333:log-group:*" }
         }
       }
     ]
   }
   ```
4. CloudWatch → **Log groups** → `/firma/app` → **Actions** → **Export data to Amazon S3**.
5. **From** und **To** setzen, Bucket wählen, **S3 Bucket prefix** (Ordner) `app`.
6. **Export**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Laufend statt einmalig | [Subscription Filter](subscription-filter-an-lambda.md) |
| Nur ein Teil der Logs | **Advanced** → **Stream prefix** |
| Dateien nach 90 Tagen löschen | [Lifecycle-Regel](../s3/lifecycle-regel.md) |

## Prüfen
**Actions** → **View all exports to Amazon S3** zeigt `Completed`. Im Bucket liegen unter `app/` Dateien mit `.gz`.

## Typische Fehler
- `GetBucketAcl call on the given bucket failed` → Policy fehlt oder Region darin falsch.
- `LimitExceededException` → es läuft schon ein Export. Warten.
- Neueste Zeilen fehlen → sie sind erst nach bis zu 12 Stunden bereit.

## Aufräumen
Bucket mit **Empty** leeren, dann löschen.

## Mehr dazu
[CloudWatch einfach erklärt](einfach-erklaert.md) · [Policy: Log-Export](../../Policy/s3/s3-bucket-policy-logs-export.md) · [AWS: Export](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/S3ExportTasksConsole.html)
