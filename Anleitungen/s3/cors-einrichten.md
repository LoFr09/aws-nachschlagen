[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# CORS am Bucket einrichten

**Dienst:** S3 · **Stichwörter:** s3, cors, cross-origin, browser, javascript, fetch, upload aus webseite, allowed origins, preflight, options, Access-Control-Allow-Origin, CORS is not enabled for this bucket, This CORS request is not allowed, put-bucket-cors

## Ziel
Die Webseite `https://www.example.com` darf per JavaScript Dateien aus dem Bucket lesen und hochladen.

## Voraussetzungen
Bucket vorhanden. CORS gibt keine Rechte: Der Zugriff selbst braucht weiter eine Policy oder eine [Presigned URL](presigned-url.md).

## Schritte in der Konsole
1. S3 → **General purpose buckets** → Bucket öffnen → Tab **Permissions**.
2. **Cross-origin resource sharing (CORS)** → **Edit**.
3. JSON einfügen, Origin anpassen → **Save changes**.

```json
[
  {
    "AllowedOrigins": ["https://www.example.com"],
    "AllowedMethods": ["GET", "PUT"],
    "AllowedHeaders": ["*"],
    "ExposeHeaders": ["ETag"],
    "MaxAgeSeconds": 3000
  }
]
```

## Schritte mit der CLI
Die CLI braucht `CORSRules` aussen herum, die Konsole nur die Liste.
```bash
BUCKET=firma-reports

cat > cors.json <<'EOF'
{
  "CORSRules": [
    {
      "AllowedOrigins": ["https://www.example.com"],
      "AllowedMethods": ["GET", "PUT"],
      "AllowedHeaders": ["*"],
      "ExposeHeaders": ["ETag"],
      "MaxAgeSeconds": 3000
    }
  ]
}
EOF
aws s3api put-bucket-cors --bucket $BUCKET --cors-configuration file://cors.json
```

## Prüfen, ob es geht
```bash
URL=https://$BUCKET.s3.eu-central-1.amazonaws.com/test.txt

# Erlaubte Seite
curl -s -i -X OPTIONS $URL \
  -H "Origin: https://www.example.com" \
  -H "Access-Control-Request-Method: PUT"
# erwartet: 200 und "Access-Control-Allow-Origin: https://www.example.com"

# Fremde Seite
curl -s -i -X OPTIONS $URL \
  -H "Origin: https://boese.example.net" \
  -H "Access-Control-Request-Method: PUT"
# erwartet: 403 "This CORS request is not allowed"
```

## Typische Fehler
- `CORS is not enabled for this bucket` → keine CORS-Konfiguration am Bucket.
- `This CORS request is not allowed` → Origin, Methode oder Header passt nicht zur Regel.
- Origin mit `/` am Ende oder `http` statt `https` → muss genau so stehen, wie der Browser ihn sendet.
- `OPTIONS` in `AllowedMethods` abgelehnt → erlaubt sind nur GET, PUT, POST, DELETE, HEAD.
- CORS stimmt, trotzdem `AccessDenied` → die Berechtigung fehlt, nicht CORS.

## Aufräumen
```bash
aws s3api delete-bucket-cors --bucket $BUCKET
```

## Mehr dazu
- [AWS: Elemente einer CORS-Konfiguration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ManageCorsUsing.html)
- [AWS: CORS-Fehler beheben](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cors-troubleshooting.html)
