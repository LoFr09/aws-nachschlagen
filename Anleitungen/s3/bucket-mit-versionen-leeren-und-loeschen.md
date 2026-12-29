[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Bucket mit Versionen leeren und löschen

**Dienst:** S3 · **Stichwörter:** s3, bucket löschen, bucket leeren, empty bucket, BucketNotEmpty, versionen löschen, delete marker, versioning, list-object-versions, delete-objects, rb force, multipart

## Ziel
Einen Bucket mit allen alten Versionen leeren und löschen. **Das lässt sich nicht rückgängig machen.**

## Voraussetzungen
Du darfst Versionen und den Bucket löschen: `s3:ListBucket`, `s3:ListBucketVersions`, `s3:DeleteObject`, `s3:DeleteObjectVersion`, `s3:DeleteBucket`.

## Schritte in der Konsole
1. S3 → **General purpose buckets** → Bucket öffnen. Ist es der richtige?
2. Zurück zur Liste → Bucket markieren → **Empty**.
3. Verlangten Text eintippen → **Empty**. Das löscht auch alle Versionen.
4. Zurück zur Liste → Bucket markieren → **Delete**.
5. Bucket-Namen eintippen → **Delete bucket**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nur eine Datei endgültig löschen | Bucket → **Show versions** → alle Versionen der Datei markieren → **Delete** |
| Bucket leeren, aber behalten | nach Schritt 3 aufhören |
| alte Versionen automatisch löschen | [Lifecycle-Regel](lifecycle-regel.md) |

## Prüfen
Der Bucket steht nicht mehr in der Liste.

## Typische Fehler
- `BucketNotEmpty` → alte Versionen sind noch da. Nochmals **Empty**.
- `AccessDenied` beim Leeren → [Object Lock](object-lock-gegen-loeschen.md) oder ein Deny in der Bucket Policy sperrt.
- Bucket ist leer, Löschen geht nicht → ein Access Point (eigener Zugang zum Bucket) hängt daran. Zuerst löschen.
- Bucket füllt sich wieder → Logs oder Replikation schreiben hinein. Zuerst dort ausschalten.

## Aufräumen
Nichts mehr zu tun.

## Mehr dazu
[S3 einfach erklärt](einfach-erklaert.md) · [AWS: Bucket leeren](https://docs.aws.amazon.com/AmazonS3/latest/userguide/empty-bucket.html) · [AWS: Bucket löschen](https://docs.aws.amazon.com/AmazonS3/latest/userguide/delete-bucket.html)
