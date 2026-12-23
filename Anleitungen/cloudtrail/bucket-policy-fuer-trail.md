[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Bestehenden Bucket für einen Trail freigeben

**Dienst:** CloudTrail, S3 · **Stichwörter:** bucket policy, InsufficientS3BucketPolicyException, aws:SourceArn, bucket-owner-full-control, prefix, s3-key-prefix, bestehender bucket, policy ergänzen

## Ziel
Ein Bucket mit schon vorhandener Policy nimmt zusätzlich die Logs von `konto-trail` an, im Ordner `audit/`.

## Voraussetzungen
Bucket `firma-logs-111122223333` existiert. **Requester Pays** ist ausgeschaltet.

## Schritte in der Konsole
1. S3 → Bucket → **Permissions** → **Bucket policy** → **Edit**.
2. Die zwei Statements aus `trail-statements.json` (unten) in die Liste `Statement` **einfügen**, mit Komma getrennt. Nichts Bestehendes löschen.
3. `${BUCKET}`, `${KONTO}`, `${AWS_REGION}`, `${TRAIL}` und `${PREFIX}` durch echte Werte ersetzen.
4. **Save changes**.
5. CloudTrail → **Trails** → **Create trail** → **Trail name** `konto-trail`.
6. **Use existing S3 bucket** → Bucket wählen, **Prefix** `audit`.
7. **Log file SSE-KMS encryption** ausschalten → **Next** → **Next** → **Create trail**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
TRAIL=konto-trail
BUCKET=firma-logs-$KONTO
PREFIX=audit

# 1. Bestehende Policy sichern. Gibt es keine, mit leerer Liste starten.
aws s3api get-bucket-policy --bucket $BUCKET --query Policy --output text > policy-alt.json \
  || echo '{"Version":"2012-10-17","Statement":[]}' > policy-alt.json

# 2. Die zwei Statements für CloudTrail
cat > trail-statements.json <<EOF
[
  {
    "Sid": "CloudTrailAclPruefen",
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
    "Sid": "CloudTrailSchreiben",
    "Effect": "Allow",
    "Principal": { "Service": "cloudtrail.amazonaws.com" },
    "Action": "s3:PutObject",
    "Resource": "arn:aws:s3:::${BUCKET}/${PREFIX}/AWSLogs/${KONTO}/*",
    "Condition": {
      "StringEquals": {
        "s3:x-amz-acl": "bucket-owner-full-control",
        "aws:SourceArn": "arn:aws:cloudtrail:${AWS_REGION}:${KONTO}:trail/${TRAIL}"
      }
    }
  }
]
EOF

# 3. Zusammenfügen und setzen
jq --slurpfile neu trail-statements.json '.Statement += $neu[0]' policy-alt.json > policy-neu.json
aws s3api put-bucket-policy --bucket $BUCKET --policy file://policy-neu.json

# 4. Trail mit Prefix anlegen und einschalten
aws cloudtrail create-trail --name $TRAIL --s3-bucket-name $BUCKET \
  --s3-key-prefix $PREFIX --is-multi-region-trail --enable-log-file-validation
aws cloudtrail start-logging --name $TRAIL
```
Ohne Prefix: `/${PREFIX}` in der `Resource` und `--s3-key-prefix` weglassen.

## Prüfen, ob es geht
```bash
aws s3api get-bucket-policy --bucket $BUCKET --query Policy --output text | jq '.Statement[].Sid'
aws cloudtrail get-trail-status --name $TRAIL --query '[IsLogging,LatestDeliveryError]'
# nach etwa 10 Minuten
aws s3 ls s3://$BUCKET/$PREFIX/AWSLogs/$KONTO/CloudTrail/
```
Erwartet: alte und neue Sids, `true` ohne Fehler, danach Ordner pro Region.

## Typische Fehler
- `InsufficientS3BucketPolicyException` → Prefix, Konto, Region oder Trail-Name stimmt nicht überein.
- Andere Rechte sind weg → Policy ersetzt statt ergänzt. `policy-alt.json` zurückspielen.
- Trail läuft, aber es kommt nichts → ein `Deny` in der alten Policy trifft auch CloudTrail.
- `create-trail` meldet, dass es den Trail schon gibt → `update-trail` mit denselben Optionen.

## Aufräumen
```bash
aws cloudtrail delete-trail --name $TRAIL
aws s3 rm s3://$BUCKET/$PREFIX/ --recursive
# Alte Policy zurück. War vorher keine da: delete-bucket-policy
if [ "$(jq '.Statement | length' policy-alt.json)" -gt 0 ]; then
  aws s3api put-bucket-policy --bucket $BUCKET --policy file://policy-alt.json
else
  aws s3api delete-bucket-policy --bucket $BUCKET
fi
```

## Mehr dazu
- AWS: [Bucket Policy für CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/create-s3-bucket-policy-for-cloudtrail.html)
- [Policy: Bucket für CloudTrail](../../Policy/s3/s3-bucket-policy-cloudtrail.md)
- [Trail mit neuem Bucket](trail-fuer-alle-regionen.md)
