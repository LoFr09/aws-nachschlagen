[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Nur einen Ordner im Bucket öffentlich lesbar machen

**Dienst:** S3 · **Stichwörter:** s3, öffentlich, public read, public access, block public access, bucket policy, präfix, ordner freigeben, anonym lesen, AccessDenied, 403, BlockPublicPolicy, RestrictPublicBuckets

## Ziel
Alles im Ordner `public/` kann jeder lesen. Der Rest bleibt privat.

## Voraussetzungen
Ein Bucket mit je einer Datei in `public/` und `intern/`. Steht in der Aufgabe «nicht öffentlich», nimm [CloudFront mit OAC](../cloudfront/distribution-vor-privatem-s3-mit-oac.md).

## Schritte in der Konsole
1. S3 → Bucket öffnen → Tab **Permissions**.
2. **Block public access (bucket settings)** → **Edit**.
3. **Block all public access** abwählen.
4. Die zwei Haken zu **ACLs** wieder setzen. Die zwei zu **policies** bleiben leer.
5. **Save changes** und bestätigen.
6. **Bucket policy** → **Edit** → Text einfügen, Bucket-Name anpassen → **Save changes**.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NurPublicLesen",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::firma-reports/public/*"
    }
  ]
}
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| ganzer Bucket öffentlich | `firma-reports/*` |
| nur eine Datei | `firma-reports/public/logo.png` |
| nur für eine gewisse Zeit | [Presigned URL](presigned-url.md) |

## Prüfen
Privates Browserfenster, **Object URL** der Dateien öffnen: `public/…` erscheint, `intern/…` zeigt `AccessDenied`.

## Typische Fehler
- Policy lässt sich nicht speichern → Schritte 2 bis 5 zuerst.
- Trotzdem 403 → Sperre im Konto: S3 → **Block Public Access settings for this account**. Oder der Dateiname ist falsch.
- `intern/` ist auch offen → in der Policy fehlt `public/`.

## Aufräumen
Policy löschen, dann **Block all public access** wieder einschalten.

## Mehr dazu
[S3 einfach erklärt](einfach-erklaert.md) · [Website im Bucket](static-website-hosting.md) · [Policy: öffentlich lesen](../../Policy/s3/s3-bucket-policy-oeffentlich-lesen.md) · [AWS: Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)
