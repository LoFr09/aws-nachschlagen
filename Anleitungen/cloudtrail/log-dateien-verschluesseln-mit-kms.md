[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Trail-Logs mit eigenem KMS-Key verschlüsseln

**Dienst:** CloudTrail, KMS · **Stichwörter:** sse-kms, kms key, key policy, update-trail, kms-key-id, GenerateDataKey, InsufficientEncryptionPolicyException, logs verschlüsseln

## Ziel
Die Logs von `konto-trail` sind mit dem Key `alias/cloudtrail-logs` verschlüsselt.

## Voraussetzungen
- Trail läuft: [Trail für alle Regionen](trail-fuer-alle-regionen.md).
- Der Key muss in derselben Region liegen wie der S3-Bucket.
- Ein eigener KMS-Key kostet laufend.

## Schritte in der Konsole
1. CloudTrail → **Trails** → `konto-trail`.
2. Bei **General details** auf **Edit**.
3. **Log file SSE-KMS encryption:** **Enabled**.
4. **New** wählen, **AWS KMS alias** `cloudtrail-logs`. Die Key Policy schreibt CloudTrail selbst.
5. **Save changes**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
TRAIL=konto-trail

# 1. Key Policy: Konto verwaltet und liest, CloudTrail verschlüsselt
cat > key-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "KontoVerwaltet",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::${KONTO}:root" },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "CloudTrailVerschluesselt",
      "Effect": "Allow",
      "Principal": { "Service": "cloudtrail.amazonaws.com" },
      "Action": "kms:GenerateDataKey*",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:SourceArn": "arn:aws:cloudtrail:${AWS_REGION}:${KONTO}:trail/${TRAIL}"
        },
        "StringLike": {
          "kms:EncryptionContext:aws:cloudtrail:arn": "arn:aws:cloudtrail:*:${KONTO}:trail/*"
        }
      }
    },
    {
      "Sid": "CloudTrailPrueftKey",
      "Effect": "Allow",
      "Principal": { "Service": "cloudtrail.amazonaws.com" },
      "Action": ["kms:DescribeKey", "kms:Decrypt"],
      "Resource": "*"
    }
  ]
}
EOF

# 2. Key und Alias
KEY_ID=$(aws kms create-key --description "CloudTrail Logs" \
  --policy file://key-policy.json --query KeyMetadata.KeyId --output text)
aws kms create-alias --alias-name alias/cloudtrail-logs --target-key-id $KEY_ID

# 3. Trail umstellen
aws cloudtrail update-trail --name $TRAIL --kms-key-id alias/cloudtrail-logs
```
Wer die Logs lesen soll, braucht in seiner IAM Policy `s3:GetObject` auf den Bucket und `kms:Decrypt` auf diesen Key.

## Prüfen, ob es geht
```bash
aws cloudtrail describe-trails --trail-name-list $TRAIL \
  --query 'trailList[0].KmsKeyId' --output text

# etwa 10 Minuten später: neueste Datei ansehen
BUCKET=$(aws cloudtrail describe-trails --trail-name-list $TRAIL \
  --query 'trailList[0].S3BucketName' --output text)
DATEI=$(aws s3api list-objects-v2 --bucket $BUCKET \
  --prefix AWSLogs/$KONTO/CloudTrail/$AWS_REGION/ \
  --query 'sort_by(Contents,&LastModified)[-1].Key' --output text)
aws s3api head-object --bucket $BUCKET --key "$DATEI" \
  --query '[ServerSideEncryption,SSEKMSKeyId]'
```
Erwartet: ARN des Keys, dann `aws:kms` und dieselbe ARN.

## Typische Fehler
- `InsufficientEncryptionPolicyException` → Key Policy: Trail-Name, Konto oder Region falsch.
- `KmsKeyNotFoundException` → Key liegt in einer anderen Region als der Bucket.
- `AccessDenied` beim Lesen der Logs → `kms:Decrypt` fehlt.
- Alte Dateien haben noch keinen Key → nur neue Dateien werden so verschlüsselt.
- Keine neuen Logs mehr → Key ist deaktiviert oder zum Löschen vorgemerkt.

## Aufräumen
```bash
# Zuerst den Key vom Trail nehmen, sonst liefert der Trail keine Logs mehr
aws cloudtrail update-trail --name $TRAIL --kms-key-id ""
aws kms delete-alias --alias-name alias/cloudtrail-logs
aws kms schedule-key-deletion --key-id $KEY_ID --pending-window-in-days 7
```
Nach dem Löschen des Keys sind die damit verschlüsselten Logs nicht mehr lesbar.

## Mehr dazu
- AWS: [Key Policy für CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/create-kms-key-policy-for-cloudtrail.html), [Verschlüsselung mit der CLI](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-encryption-cli.html)
- [Key Policy anpassen](../kms/key-policy-anpassen.md)
- [Policy: KMS-Key nutzen](../../Policy/secrets-ssm-kms/kms-key-nutzen.md)
