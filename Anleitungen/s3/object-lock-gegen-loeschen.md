[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Object Lock: Dateien gegen Löschen sperren

**Dienst:** S3 · **Stichwörter:** s3, object lock, worm, retention, aufbewahrung, governance, compliance, legal hold, löschschutz, ransomware, unveränderbar, bypass-governance-retention, put-object-lock-configuration, AccessDenied

## Ziel
Jede neue Datei im Bucket ist 1 Tag lang gegen Löschen und Überschreiben gesperrt.

**Achtung:** Zum Üben nur **Governance** nehmen. Bei **Compliance** kann bis zum Ablauf niemand löschen, auch root nicht. Object Lock lässt sich am Bucket nicht mehr ausschalten.

## Voraussetzungen
Keine. Der Bucket wird hier neu angelegt.

## Schritte in der Konsole
1. S3 → **Create bucket**, Name `firma-archiv-111122223333`.
2. **Bucket Versioning**: **Enable**.
3. **Advanced settings** → **Object Lock**: **Enable** und bestätigen.
4. **Create bucket**.
5. Bucket öffnen → Tab **Properties** → **Object Lock** → **Edit**.
6. **Default retention**: **Enable**.
7. **Retention mode**: **Governance mode**.
8. **Default retention period**: `1` Tag → **Save changes**.

Bestehender Bucket: Versioning einschalten, dann ab Schritt 5, zuerst **Object Lock** → **Enable**.

## Schritte mit der CLI
```bash
BUCKET=firma-archiv-111122223333

# 1. Bucket mit Object Lock
aws s3api create-bucket --bucket $BUCKET --region eu-central-1 \
  --create-bucket-configuration LocationConstraint=eu-central-1 \
  --object-lock-enabled-for-bucket

# 2. Standard: 1 Tag Governance
aws s3api put-object-lock-configuration --bucket $BUCKET \
  --object-lock-configuration \
  '{"ObjectLockEnabled":"Enabled","Rule":{"DefaultRetention":{"Mode":"GOVERNANCE","Days":1}}}'

# 3. Testdatei hochladen und Version merken
echo "vertrag" > vertrag.txt
aws s3 cp vertrag.txt s3://$BUCKET/vertrag.txt
VERSION=$(aws s3api head-object --bucket $BUCKET --key vertrag.txt \
  --query VersionId --output text)
```
Nur wenn verlangt, einzelne Datei ohne Ablaufdatum sperren (Legal Hold):
```bash
aws s3api put-object-legal-hold --bucket $BUCKET --key vertrag.txt --legal-hold Status=ON
```

## Prüfen, ob es geht
```bash
aws s3api get-object-retention --bucket $BUCKET --key vertrag.txt
# erwartet: "Mode": "GOVERNANCE" und ein Datum von morgen

aws s3api delete-object --bucket $BUCKET --key vertrag.txt --version-id $VERSION
# erwartet: AccessDenied
```

## Typische Fehler
- Löschen ohne `--version-id` klappt → das setzt nur einen Delete Marker, die gesperrte Version ist noch da.
- Alte Dateien sind nicht gesperrt → der Standard gilt nur für neue Uploads, alte einzeln mit `put-object-retention` sperren.
- Konsole löscht trotz Sperre → mit dem Recht `s3:BypassGovernanceRetention` umgeht sie Governance automatisch.
- Mit Bypass immer noch `AccessDenied` → Legal Hold ist an, zuerst ausschalten.

## Aufräumen
```bash
aws s3api put-object-legal-hold --bucket $BUCKET --key vertrag.txt --legal-hold Status=OFF
aws s3api delete-object --bucket $BUCKET --key vertrag.txt \
  --version-id $VERSION --bypass-governance-retention
aws s3api delete-bucket --bucket $BUCKET
```
Bei `BucketNotEmpty`: [Bucket mit Versionen leeren](bucket-mit-versionen-leeren-und-loeschen.md).

## Mehr dazu
- [AWS: Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)
- [AWS: Object Lock einrichten](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock-configure.html)
- [Policy: Löschen verbieten](../../Policy/s3/s3-loeschen-verbieten.md)
