[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Bucket privat anlegen, Versioning und SSE-KMS einschalten

**Dienst:** S3 · **Stichwörter:** s3, bucket, privat, block public access, versioning, versionierung, default encryption, sse-kms, kms, bucket key, verschlüsselung, create-bucket

## Ziel
Ein Bucket (Ablage für Dateien), den niemand von aussen lesen kann. Er behält alte Versionen und verschlüsselt mit deinem eigenen KMS-Key (Schlüssel von AWS).

## Schritte in der Konsole
1. KMS → **Customer managed keys** → **Create key** → Symmetric, Encrypt and decrypt.
2. Alias `firma-reports`, ohne `alias/` davor. Key fertig anlegen.
3. S3 → **Create bucket**, Name `firma-reports`, Region `eu-central-1`.
4. **Block Public Access**: alle vier Haken lassen.
5. **Bucket Versioning**: **Enable**.
6. **Default encryption**: **SSE-KMS**, dann deinen Key `firma-reports` wählen, nicht `aws/s3`.
7. **Bucket Key**: **Enable** → **Create bucket**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nur «verschlüsselt» | SSE-S3 lassen, Schritte 1 und 2 weg |
| Bucket besteht schon | **Properties** → Versioning oder Encryption → **Edit** |
| nur verschlüsselt hochladen erlaubt | [diese Policy](../../Policy/s3/s3-nur-verschluesselt-hochladen.md) dazu |
| Tags | beim Anlegen unter **Tags** |

## Prüfen
1. **Permissions**: Block public access ist «On».
2. **Properties**: Versioning ist «Enabled», bei Encryption steht die ARN (voller Name) deines Keys.

## Typische Fehler
- Lesen gibt AccessDenied → der Leser braucht auch `kms:Decrypt` auf den Key: [Policy](../../Policy/secrets-ssm-kms/kms-key-nutzen.md).
- Name vergeben → Namen gelten weltweit, Kürzel anhängen.
- Alte Dateien nicht mit dem Key verschlüsselt → gilt nur für neue. Neu hochladen.

## Aufräumen
Bucket → **Empty**, dann **Delete**. Danach beim Key **Schedule key deletion**. Ohne diesen Schritt kostet der Key jeden Monat.

## Mehr dazu
[S3 einfach erklärt](einfach-erklaert.md) · [Nur HTTPS](bucket-policy-nur-https.md) · [Policy: Bucket verwalten](../../Policy/s3/s3-bucket-einstellungen-verwalten.md) · [Policy: Löschen verbieten](../../Policy/s3/s3-loeschen-verbieten.md) · [Key Policy](../../Policy/secrets-ssm-kms/kms-key-policy-standard.md)
