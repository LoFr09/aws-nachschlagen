[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Bestehenden Bucket für einen Trail freigeben

**Dienst:** CloudTrail, S3 · **Stichwörter:** bucket policy, InsufficientS3BucketPolicyException, aws:SourceArn, bucket-owner-full-control, prefix, s3-key-prefix, bestehender bucket, policy ergänzen

## Ziel
Ein Trail (dauerhafte Aufzeichnung) soll in einen Bucket schreiben, den es schon gibt. Dafür braucht der Bucket eine Erlaubnis.

## Voraussetzungen
Bucket `firma-logs-111122223333`. **Requester Pays** ist ausgeschaltet.

## Schritte in der Konsole
1. S3 → Bucket → **Permissions** → **Bucket policy** → **Edit**.
2. Alte Policy kopieren und als Datei sichern.
3. Die zwei Blöcke in die Liste `Statement` **einfügen**, mit Komma getrennt. Nichts Altes löschen. Ist die Policy leer, alles übernehmen:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "CloudTrailAclPruefen",
         "Effect": "Allow",
         "Principal": { "Service": "cloudtrail.amazonaws.com" },
         "Action": "s3:GetBucketAcl",
         "Resource": "arn:aws:s3:::firma-logs-111122223333",
         "Condition": { "StringEquals": {
           "aws:SourceArn": "arn:aws:cloudtrail:eu-central-1:111122223333:trail/konto-trail"
         } }
       },
       {
         "Sid": "CloudTrailSchreiben",
         "Effect": "Allow",
         "Principal": { "Service": "cloudtrail.amazonaws.com" },
         "Action": "s3:PutObject",
         "Resource": "arn:aws:s3:::firma-logs-111122223333/audit/AWSLogs/111122223333/*",
         "Condition": { "StringEquals": {
           "s3:x-amz-acl": "bucket-owner-full-control",
           "aws:SourceArn": "arn:aws:cloudtrail:eu-central-1:111122223333:trail/konto-trail"
         } }
       }
     ]
   }
   ```
4. Bucket, Konto, Region und Trail-Name anpassen → **Save changes**.
5. CloudTrail → **Trails** → **Create trail** → Name `konto-trail`.
6. **Use existing S3 bucket** → Bucket wählen, **Prefix** (Ordner) `audit`.
7. **Log file SSE-KMS encryption** ausschalten → **Next** → **Next** → **Create trail**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Kein Ordner | `/audit` in der Policy weglassen, **Prefix** leer |
| Neuer Bucket | [Trail anlegen](trail-fuer-alle-regionen.md), die Policy kommt von selbst |

## Prüfen
Nach etwa 10 Minuten liegen im Bucket Ordner unter `audit/AWSLogs/`.

## Typische Fehler
- `InsufficientS3BucketPolicyException` → Ordner, Konto, Region oder Trail-Name stimmt nicht überein.
- Andere verlieren den Zugriff → alte Policy überschrieben. Aus der Sicherung ergänzen.
- Es kommt nichts → ein `Deny` in der alten Policy trifft auch CloudTrail.

## Aufräumen
Zuerst den Trail löschen, dann den Ordner `audit/` und die zwei Blöcke.

## Mehr dazu
[CloudTrail einfach erklärt](einfach-erklaert.md) · [Policy: Bucket für CloudTrail](../../Policy/s3/s3-bucket-policy-cloudtrail.md) · [AWS: Bucket Policy](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/create-s3-bucket-policy-for-cloudtrail.html)
