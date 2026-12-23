[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Bucket mit Versionen leeren und löschen

**Dienst:** S3 · **Stichwörter:** s3, bucket löschen, bucket leeren, empty bucket, BucketNotEmpty, versionen löschen, delete marker, versioning, list-object-versions, delete-objects, rb force, multipart

## Ziel
Einen Bucket mit Versioning ganz leeren und löschen. Das lässt sich nicht rückgängig machen.

## Voraussetzungen
Rechte `s3:ListBucket`, `s3:ListBucketVersions`, `s3:DeleteObjectVersion`, `s3:DeleteObject`, `s3:DeleteBucket`.

## Schritte in der Konsole
Der schnellste Weg:
1. S3 → **General purpose buckets** → Bucket markieren → **Empty**.
2. Verlangten Text eintippen → **Empty**. Das löscht auch alle Versionen.
3. Zurück zur Liste → Bucket markieren → **Delete**.
4. Bucket-Namen eintippen → **Delete bucket**.

## Schritte mit der CLI
```bash
BUCKET=firma-reports-alt

# 1. Richtiger Bucket? Inhalt ansehen
aws s3 ls s3://$BUCKET --recursive | head

# 2. Versionen und Delete Markers löschen, je 1000 pro Runde
while true; do
  aws s3api list-object-versions --bucket $BUCKET --no-paginate --output json \
    --query '{Objects: [Versions, DeleteMarkers][].{Key:Key,VersionId:VersionId}, Quiet: `true`}' \
    > weg.json
  grep -q '"Key"' weg.json || break
  aws s3api delete-objects --bucket $BUCKET --delete file://weg.json --output json > fehler.json || break
  if grep -q '"Errors"' fehler.json; then cat fehler.json; break; fi
done

# 3. Bucket löschen
aws s3api delete-bucket --bucket $BUCKET
```
Bucket **ohne** Versioning, ein Befehl reicht:
```bash
aws s3 rb s3://$BUCKET --force
```

## Prüfen, ob es geht
```bash
aws s3api head-bucket --bucket $BUCKET
# erwartet: 404 Not Found
```

## Typische Fehler
- `BucketNotEmpty` nach `aws s3 rm --recursive` → alte Versionen sind noch da, Schleife oben laufen lassen.
- Schleife bricht mit `AccessDenied` ab → Object Lock oder ein Deny in der Bucket Policy sperrt.
- `delete-bucket` geht nicht, Bucket ist leer → Access Point hängt noch daran, zuerst löschen.
- Bucket füllt sich wieder → Logs oder Replikation schreiben noch hinein, zuerst dort ausschalten.

## Aufräumen
```bash
rm -f weg.json fehler.json
```

## Mehr dazu
- [AWS: Bucket leeren](https://docs.aws.amazon.com/AmazonS3/latest/userguide/empty-bucket.html)
- [AWS: Bucket löschen](https://docs.aws.amazon.com/AmazonS3/latest/userguide/delete-bucket.html)
- [Object Lock](object-lock-gegen-loeschen.md)
