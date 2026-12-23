[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Bucket privat anlegen, Versioning und SSE-KMS einschalten

**Dienst:** S3 · **Stichwörter:** s3, bucket, privat, block public access, versioning, versionierung, default encryption, sse-kms, kms, bucket key, verschlüsselung, create-bucket

## Ziel
Ein Bucket, der von aussen nicht lesbar ist, alte Versionen behält und jedes neue Objekt mit deinem eigenen KMS-Key verschlüsselt.

## Voraussetzungen
Keine. Für SSE-KMS mit eigenem Key wird der Key hier mit angelegt.

## Schritte in der Konsole
1. KMS → Customer managed keys → Create key. Symmetric, Encrypt and decrypt. Alias `firma-reports` (ohne `alias/` davor, das setzt die Konsole selbst).
2. S3 → Create bucket. Bucket name `firma-reports`, Region `eu-central-1`.
3. Block Public Access settings for this bucket: alle vier Haken gesetzt lassen (Block all public access).
4. Bucket Versioning: Enable.
5. Default encryption: Server-side encryption with AWS Key Management Service keys (SSE-KMS). Bei der Key-Auswahl aktiv **deinen** Key `firma-reports` wählen, nicht `aws/s3`.
6. Bucket Key: Enable.
7. Tags setzen, falls verlangt. Create bucket.

## Schritte mit der CLI
```bash
REGION=eu-central-1
BUCKET=firma-reports

# 1. KMS-Key anlegen und Alias setzen
KEY_ARN=$(aws kms create-key --description "Key fuer $BUCKET" \
  --query KeyMetadata.Arn --output text --region $REGION)
aws kms create-alias --alias-name alias/firma-reports --target-key-id "$KEY_ARN" --region $REGION

# 2. Bucket anlegen. Ausserhalb von us-east-1 braucht es die LocationConstraint
aws s3api create-bucket --bucket $BUCKET --region $REGION \
  --create-bucket-configuration LocationConstraint=$REGION

# 3. Block Public Access: alle vier an
aws s3api put-public-access-block --bucket $BUCKET \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true

# 4. Versioning einschalten
aws s3api put-bucket-versioning --bucket $BUCKET \
  --versioning-configuration Status=Enabled

# 5. Default Encryption SSE-KMS mit eigenem Key und Bucket Key
aws s3api put-bucket-encryption --bucket $BUCKET \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "aws:kms",
        "KMSMasterKeyID": "'"$KEY_ARN"'"
      },
      "BucketKeyEnabled": true
    }]
  }'

# 6. Testobjekt hochladen (wird automatisch verschluesselt)
echo "hallo" > test.txt
aws s3 cp test.txt s3://$BUCKET/test.txt
```

## Prüfen, ob es geht
```bash
aws s3api get-public-access-block --bucket firma-reports
# erwartet: alle vier Werte true

aws s3api get-bucket-versioning --bucket firma-reports
# erwartet: "Status": "Enabled"

aws s3api get-bucket-encryption --bucket firma-reports
# erwartet: "SSEAlgorithm": "aws:kms", KMSMasterKeyID = deine Key-ARN, "BucketKeyEnabled": true

aws s3api head-object --bucket firma-reports --key test.txt \
  --query '[ServerSideEncryption,SSEKMSKeyId,VersionId]'
# erwartet: "aws:kms", deine Key-ARN, eine Version-ID (nicht "null")
```
In der Konsole: Bucket → Permissions zeigt Block public access «On», Properties zeigt Bucket Versioning «Enabled» und Default encryption mit deiner Key-ARN.

## Typische Fehler
- Key-Feld nicht angefasst → `aws/s3` statt eigenem Key → beim Verschlüsseln immer aktiv den eigenen Key wählen.
- Alias heisst `alias/alias/firma-reports` → in der Konsole `alias/` mit eingetippt → nur den Namen eintragen.
- Lesen scheitert mit AccessDenied, obwohl `s3:GetObject` erlaubt ist → bei SSE-KMS braucht der Leser zusätzlich `kms:Decrypt` auf die Key-ARN (nicht den Alias) → zweites Statement in die Policy.
- `create-bucket` scheitert mit einem Fehler zur Location Constraint → `--create-bucket-configuration LocationConstraint=eu-central-1` fehlt oder passt nicht zur `--region`.
- Bucket-Name schon vergeben → Namen sind weltweit eindeutig → Kürzel anhängen.
- Alte Objekte sind nicht verschlüsselt → Default Encryption gilt nur für neue Uploads → Objekte neu hochladen.

## Aufräumen
1. Alle Objektversionen und Delete Markers löschen (Konsole: Bucket → Empty, das löscht auch Versionen).
2. Bucket löschen: `aws s3api delete-bucket --bucket firma-reports`.
3. KMS-Key: Alias löschen, dann Key zur Löschung planen (Schedule key deletion). Der Key ist erst nach der Wartezeit weg.

## Passende Policys
- [../../Policy/s3/s3-bucket-einstellungen-verwalten.md](../../Policy/s3/s3-bucket-einstellungen-verwalten.md)
- [../../Policy/s3/s3-nur-verschluesselt-hochladen.md](../../Policy/s3/s3-nur-verschluesselt-hochladen.md)
- [../../Policy/s3/s3-bucket-policy-nur-https.md](../../Policy/s3/s3-bucket-policy-nur-https.md)
- [../../Policy/s3/s3-loeschen-verbieten.md](../../Policy/s3/s3-loeschen-verbieten.md)
- [../../Policy/secrets-ssm-kms/kms-key-nutzen.md](../../Policy/secrets-ssm-kms/kms-key-nutzen.md)
- [../../Policy/secrets-ssm-kms/kms-key-policy-standard.md](../../Policy/secrets-ssm-kms/kms-key-policy-standard.md)
