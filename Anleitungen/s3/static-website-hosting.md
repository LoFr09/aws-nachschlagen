[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Static Website Hosting direkt aus S3

**Dienst:** S3 · **Stichwörter:** s3, static website hosting, statische webseite, website endpoint, index document, index.html, error document, öffentlich, public read, bucket policy, block public access, s3-website

## Ziel
Eine einfache Webseite direkt aus dem Bucket zeigen, öffentlich und nur über `http://`.

Steht in der Aufgabe «HTTPS», «Bucket privat» oder «CloudFront»? Dann [CloudFront mit OAC](../cloudfront/distribution-vor-privatem-s3-mit-oac.md) nehmen.

## Schritte in der Konsole
1. S3 → Bucket öffnen → **Upload** → `index.html` und `error.html`.
2. **Properties** → **Static website hosting** → **Edit** → **Enable**.
3. Index document `index.html`, Error document `error.html` → **Save changes**.
4. **Permissions** → **Block public access** → **Edit** → **Block all public access** abwählen → **Save changes**.
5. **Bucket policy** → **Edit** → Text einfügen, Name anpassen → **Save changes**.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "PublicReadGetObject",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::firma-reports/*"
  }]
}
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| ACLs bleiben gesperrt | die zwei Haken zu **ACLs** wieder setzen |
| auf andere Adresse umleiten | Schritt 2: **Redirect requests for an object** |
| eigene Domain ohne HTTPS | Bucket muss gleich heissen wie die Domain |

## Prüfen
**Properties** → ganz unten **Bucket website endpoint** öffnen: Startseite kommt. Mit `/gibtsnicht` kommt die Fehlerseite.

## Typische Fehler
- Policy lässt sich nicht speichern → Schritt 4 fehlt, oder die Sperre ist im ganzen Konto an.
- 403 → `/*` fehlt in der Policy, Datei fehlt oder ist mit SSE-KMS verschlüsselt. SSE-S3 nehmen.
- `Policy has invalid resource` → Bucket-Name falsch.
- Browser lädt die Datei herunter → Metadata der Datei: `Content-Type` muss `text/html` sein.

## Aufräumen
Policy löschen, Hosting auf **Disable**, **Block all public access** einschalten. Oder Bucket leeren und löschen.

## Mehr dazu
[S3 einfach erklärt](einfach-erklaert.md) · [Policy: öffentlich lesen](../../Policy/s3/s3-bucket-policy-oeffentlich-lesen.md) · [AWS: Website](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)
