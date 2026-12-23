[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Trail für alle Regionen anlegen

**Dienst:** CloudTrail, S3 · **Stichwörter:** trail, multi-region trail, create-trail, start-logging, audit, s3 bucket, is-multi-region-trail, include global service events, IsLogging, InsufficientS3BucketPolicyException

## Ziel
Der Trail `konto-trail` schreibt alle Management Events aus allen Regionen in den Bucket `firma-audit-111122223333`.

## Voraussetzungen
Keine.

## Schritte in der Konsole
1. Region **Frankfurt (eu-central-1)** wählen.
2. CloudTrail → **Trails** → **Create trail**.
3. **Trail name:** `konto-trail`.
4. **Storage location:** **Create new S3 bucket**. Die Bucket Policy setzt die Konsole selbst.
5. **Log file SSE-KMS encryption:** ausschalten, wenn nicht verlangt. Sonst entsteht ein kostenpflichtiger KMS-Key.
6. **Log file validation:** **Enabled** → **Next**.
7. **Management events** mit **Read** und **Write** → **Next**.
8. **Create trail**. Er gilt automatisch für alle Regionen.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
TRAIL=konto-trail
BUCKET=firma-audit-$KONTO

# 1. Bucket
aws s3api create-bucket --bucket $BUCKET \
  --create-bucket-configuration LocationConstraint=$AWS_REGION

# 2. Bucket Policy: CloudTrail darf schreiben, nur für diesen Trail
cat > bucket-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AclPruefen",
      "Effect": "Allow",
      "Principal": { "Service": "cloudtrail.amazonaws.com" },
      "Action": "s3:GetBucketAcl",
      "Resource": "arn:aws:s3:::${BUCKET}",
      "Condition": {
        "StringEquals": {
          "aws:SourceArn": "arn:aws:cloudtrail:${AWS_REGION}:${KONTO}:trail/${TRAIL}"
        }
      }
    },
    {
      "Sid": "Schreiben",
      "Effect": "Allow",
      "Principal": { "Service": "cloudtrail.amazonaws.com" },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::${BUCKET}/AWSLogs/${KONTO}/*",
      "Condition": {
        "StringEquals": {
          "s3:x-amz-acl": "bucket-owner-full-control",
          "aws:SourceArn": "arn:aws:cloudtrail:${AWS_REGION}:${KONTO}:trail/${TRAIL}"
        }
      }
    }
  ]
}
EOF
aws s3api put-bucket-policy --bucket $BUCKET --policy file://bucket-policy.json

# 3. Trail anlegen
aws cloudtrail create-trail --name $TRAIL --s3-bucket-name $BUCKET \
  --is-multi-region-trail --enable-log-file-validation

# 4. Einschalten. Ohne diesen Befehl zeichnet der Trail nichts auf!
aws cloudtrail start-logging --name $TRAIL
```

## Prüfen, ob es geht
```bash
aws cloudtrail get-trail-status --name $TRAIL \
  --query '[IsLogging,LatestDeliveryTime,LatestDeliveryError]'
aws cloudtrail describe-trails --trail-name-list $TRAIL \
  --query 'trailList[0].[IsMultiRegionTrail,LogFileValidationEnabled]'
# nach etwa 5 bis 10 Minuten
aws s3 ls s3://$BUCKET/AWSLogs/$KONTO/CloudTrail/
```
Erwartet: `true` und kein Fehler, dann `true, true`, dann ein Ordner pro Region mit Aktivität.

## Typische Fehler
- `InsufficientS3BucketPolicyException` → Bucket, Konto, Region oder Trail-Name in der Policy falsch.
- `IsLogging` ist `false` → `start-logging` vergessen.
- `BucketAlreadyExists` → Bucket-Namen sind weltweit eindeutig, anderen Namen nehmen.
- Trail lässt sich nicht ändern → in die Region wechseln, in der er angelegt wurde.
- Unerwartete Kosten → ein anderer Trail zeichnet schon Management Events auf. Jede weitere Kopie kostet.

## Aufräumen
```bash
# Zuerst der Trail, sonst schreibt er weiter in den Bucket
aws cloudtrail delete-trail --name $TRAIL
aws s3 rm s3://$BUCKET --recursive
aws s3api delete-bucket --bucket $BUCKET
```

## Mehr dazu
- AWS: [Trail in der Konsole anlegen](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-create-a-trail-using-the-console-first-time.html), [Multi-Region Trails](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-multi-region-trails.html)
- [Bestehenden Bucket verwenden](bucket-policy-fuer-trail.md)
- [Trail nach CloudWatch Logs](trail-nach-cloudwatch-logs.md)
- [Policy: Bucket für CloudTrail](../../Policy/s3/s3-bucket-policy-cloudtrail.md)
