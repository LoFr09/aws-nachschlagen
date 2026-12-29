[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# CORS am Bucket einrichten

**Dienst:** S3 · **Stichwörter:** s3, cors, cross-origin, browser, javascript, fetch, upload aus webseite, allowed origins, preflight, options, Access-Control-Allow-Origin, CORS is not enabled for this bucket, This CORS request is not allowed, put-bucket-cors

## Ziel
Eine Webseite darf per JavaScript Dateien aus dem Bucket lesen oder hochladen. Ohne CORS (Erlaubnis für fremde Webseiten) blockiert der Browser das.

## Voraussetzungen
CORS gibt **keine** Rechte. Der Zugriff braucht weiter eine Policy oder eine [Presigned URL](presigned-url.md).

## Schritte in der Konsole
1. S3 → **General purpose buckets** → Bucket öffnen → Tab **Permissions**.
2. **Cross-origin resource sharing (CORS)** → **Edit**.
3. Text einfügen, Adresse der Webseite anpassen.
4. **Save changes**.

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

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nur lesen | `"AllowedMethods": ["GET"]` |
| Formular lädt hoch | `"POST"` dazu |
| mehrere Webseiten | `["https://a.example.com", "https://b.example.com"]` |
| jede Webseite | `"AllowedOrigins": ["*"]` |

## Prüfen
Webseite im Browser öffnen → F12 → **Console**. Beim Laden der Datei steht dort kein CORS-Fehler.

## Typische Fehler
- `CORS is not enabled for this bucket` → am Bucket ist nichts eingetragen.
- `This CORS request is not allowed` → Adresse, Methode oder Header passt nicht. Kein `/` am Ende, `http` und `https` sind verschieden.
- `OPTIONS` wird abgelehnt → erlaubt sind nur GET, PUT, POST, DELETE, HEAD.
- `AccessDenied` → es fehlt die Berechtigung, nicht CORS.

## Aufräumen
**Permissions** → CORS → **Edit** → Text löschen → **Save changes**.

## Mehr dazu
[S3 einfach erklärt](einfach-erklaert.md) · [AWS: CORS einstellen](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ManageCorsUsing.html) · [AWS: CORS-Fehler](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cors-troubleshooting.html)
