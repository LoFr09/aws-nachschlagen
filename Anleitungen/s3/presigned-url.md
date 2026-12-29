[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Presigned URL für ein privates Objekt erzeugen

**Dienst:** S3 · **Stichwörter:** s3, presigned url, presign, vorsigniert, temporärer link, download link, teilen, share, expires-in, ablaufzeit, privat, getobject

## Ziel
Ein Link, mit dem jemand eine private Datei für kurze Zeit herunterladen kann. Der Bucket bleibt privat.

## Voraussetzungen
Der Link hat **deine** Rechte. Du brauchst `s3:GetObject` auf die Datei: [Policy](../../Policy/s3/s3-ein-objekt-lesen.md). Bei KMS-Verschlüsselung auch [`kms:Decrypt`](../../Policy/secrets-ssm-kms/kms-key-nutzen.md).

## Schritte in der Konsole
1. S3 → **General purpose buckets** → `firma-reports`.
2. Datei anhaken.
3. **Object actions** → **Share with a presigned URL**.
4. Dauer eintragen, höchstens 12 Stunden.
5. **Create presigned URL**. Der Link ist kopiert.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| länger als 12 Stunden, bis 7 Tage | nur per CLI, siehe unten |
| Link zum **Hochladen** | geht nur mit Code: [AWS-Beispiel](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html) |
| Dateien hinter CloudFront | [Signed URL](../cloudfront/signed-urls-mit-key-group.md) |

In der CloudShell (Befehlszeile in der Konsole), Dauer in Sekunden:

```bash
aws s3 presign s3://firma-reports/reports/monat.csv --expires-in 604800 --region eu-central-1
```

## Prüfen
1. Link im privaten Browserfenster öffnen: Die Datei kommt.
2. Nur den Teil vor `?` öffnen: `AccessDenied`.

## Typische Fehler
- Link gibt 403 → du selbst darfst die Datei nicht lesen.
- Link endet zu früh → mit einer Rolle angemeldet. Dann gilt er nur, bis deine Anmeldung abläuft.
- Signatur-Fehler → Link unvollständig kopiert oder falsche Region.

## Aufräumen
Nichts. Der Link läuft ab.

## Mehr dazu
[S3 einfach erklärt](einfach-erklaert.md) · [AWS: Presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html)
