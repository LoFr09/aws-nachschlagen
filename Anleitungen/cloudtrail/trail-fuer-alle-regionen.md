[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Trail für alle Regionen anlegen

**Dienst:** CloudTrail, S3 · **Stichwörter:** trail, multi-region trail, create-trail, start-logging, audit, s3 bucket, is-multi-region-trail, include global service events, IsLogging, InsufficientS3BucketPolicyException

## Ziel
Ein Trail speichert alle Aktionen im Konto dauerhaft in einen S3-Bucket. Er gilt für alle Regionen.

## Schritte in der Konsole
1. Region **Frankfurt (eu-central-1)** wählen.
2. CloudTrail → **Trails** → **Create trail**.
3. **Trail name:** `konto-trail`.
4. **Storage location:** **Create new S3 bucket**, Name `firma-audit-111122223333`.
5. **Log file SSE-KMS encryption:** ausschalten, wenn nicht verlangt. Sonst entsteht ein Schlüssel, der kostet.
6. **Log file validation:** **Enabled** → **Next**.
7. **Management events** mit **Read** und **Write** → **Next**.
8. **Create trail**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Vorhandener Bucket | [Bucket Policy](bucket-policy-fuer-trail.md) |
| Eigener Schlüssel | [KMS](log-dateien-verschluesseln-mit-kms.md) |
| Alarm oder schnelle Suche | [CloudWatch Logs](trail-nach-cloudwatch-logs.md) |
| Zugriff auf Dateien aufzeichnen | [Data Events](data-events-fuer-s3.md) |
| Alle Konten der Firma | im Hauptkonto **Enable for all accounts in my organization** |

## Prüfen
1. In der Liste **Trails** steht bei `konto-trail` der Status **Logging**.
2. Nach etwa 10 Minuten liegen im Bucket Dateien unter `AWSLogs/`.

## Typische Fehler
- Status ist aus → Trail öffnen → **Start logging**.
- `BucketAlreadyExists` → der Name ist weltweit vergeben. Anderen nehmen.
- Trail lässt sich nicht ändern → in die Region wechseln, in der er angelegt wurde.
- Unerwartete Kosten → es gibt schon einen Trail. Jeder weitere kostet.

## Aufräumen
Zuerst den Trail löschen, sonst schreibt er weiter. Dann den Bucket leeren und löschen.

## Mehr dazu
[CloudTrail einfach erklärt](einfach-erklaert.md) · [Policy: Bucket für CloudTrail](../../Policy/s3/s3-bucket-policy-cloudtrail.md) · AWS: [Trail anlegen](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-create-a-trail-using-the-console-first-time.html), [Alle Regionen](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-multi-region-trails.html)
