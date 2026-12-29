[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Server Access Logs einschalten

**Dienst:** S3 · **Stichwörter:** s3, server access logging, access logs, zugriffsprotokoll, wer hat zugegriffen, logging.s3.amazonaws.com, target bucket, put-bucket-logging, InvalidTargetBucketForLogging

## Ziel
S3 schreibt auf, wer auf den Bucket zugreift. Die Protokolle (Logs) landen in einem zweiten Bucket.

## Voraussetzungen
Bucket `firma-reports`. Der Log-Bucket muss im selben Konto und in derselben Region sein, mit SSE-S3 (Standard-Verschlüsselung) und ohne Object Lock.

## Schritte in der Konsole
1. S3 → **Create bucket**, Name `firma-reports-logs`, Encryption SSE-S3 lassen → **Create bucket**.
2. `firma-reports` öffnen → Tab **Properties**.
3. **Server access logging** → **Edit** → **Enable**.
4. **Destination bucket**: `firma-reports-logs`, Präfix (Ordner) `zugriffe/`.
5. **Save changes**. Die Policy am Log-Bucket setzt die Konsole selbst.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| schnell und lückenlos, mit Benutzer | [CloudTrail Data Events](../cloudtrail/data-events-fuer-s3.md) |
| Logs nach 90 Tagen löschen | [Lifecycle-Regel](lifecycle-regel.md) am Log-Bucket |
| Logs von CloudFront | [Standard Logs](../cloudfront/standard-logs-nach-s3.md) |

## Prüfen
**Properties** → **Server access logging** ist «Enabled» mit dem richtigen Ziel. Die ersten Logs kommen oft erst nach Stunden.

## Typische Fehler
- Keine Logs nach einem Tag → Policy am Log-Bucket fehlt oder nennt einen anderen Ordner.
- Keine oder unlesbare Logs → Log-Bucket nutzt SSE-KMS. Auf SSE-S3 stellen.
- Logs wachsen endlos → Quelle und Ziel sind derselbe Bucket.

## Aufräumen
Logging auf **Disable**, dann den Log-Bucket leeren und löschen. Bis zu einer Stunde lang können noch Logs kommen.

## Mehr dazu
[S3 einfach erklärt](einfach-erklaert.md) · [AWS: Server Access Logging](https://docs.aws.amazon.com/AmazonS3/latest/userguide/enable-server-access-logging.html)
