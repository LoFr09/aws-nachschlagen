[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Logs einmalig nach S3 exportieren

**Dienst:** CloudWatch Logs, S3 · **Stichwörter:** export task, create-export-task, logs archivieren, s3 export, bucket policy, GetBucketAcl failed, PutObject call on the given bucket failed, millisekunden

## Ziel
Die Logs der letzten 24 Stunden aus `/firma/app` liegen als `.gz` im Bucket `firma-log-export-111122223333`.

## Voraussetzungen
- Log Group `/firma/app` mit Einträgen.
- Bucket in **derselben Region** wie die Log Group.
- Nur ein Export gleichzeitig pro Konto. Die neuesten Einträge können fehlen, sie sind erst nach bis zu 12 Stunden exportierbar.

## Schritte in der Konsole
1. S3 → **Create bucket** → Name `firma-log-export-111122223333` → **Create bucket**.
2. Bucket öffnen → **Permissions** → **Bucket policy** → **Edit** → Policy unten mit eigener Kontonummer einfügen → **Save changes**.
3. CloudWatch → **Log groups** → `/firma/app`.
4. **Actions** → **Export data to Amazon S3**.
5. **From** und **To** setzen.
6. Bucket wählen, **S3 Bucket prefix** `app`.
7. **Export**.
8. Status: **Actions** → **View all exports to Amazon S3**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
LOG_GROUP=/firma/app
BUCKET=firma-log-export-$KONTO

# 1. Bucket
aws s3api create-bucket --bucket $BUCKET \
  --create-bucket-configuration LocationConstraint=$AWS_REGION

# 2. CloudWatch Logs darf schreiben
cat > bucket-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AclLesen",
      "Effect": "Allow",
      "Principal": { "Service": "logs.${AWS_REGION}.amazonaws.com" },
      "Action": "s3:GetBucketAcl",
      "Resource": "arn:aws:s3:::${BUCKET}",
      "Condition": {
        "StringEquals": { "aws:SourceAccount": "${KONTO}" },
        "ArnLike": { "aws:SourceArn": "arn:aws:logs:${AWS_REGION}:${KONTO}:log-group:*" }
      }
    },
    {
      "Sid": "Schreiben",
      "Effect": "Allow",
      "Principal": { "Service": "logs.${AWS_REGION}.amazonaws.com" },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::${BUCKET}/*",
      "Condition": {
        "StringEquals": {
          "s3:x-amz-acl": "bucket-owner-full-control",
          "aws:SourceAccount": "${KONTO}"
        },
        "ArnLike": { "aws:SourceArn": "arn:aws:logs:${AWS_REGION}:${KONTO}:log-group:*" }
      }
    }
  ]
}
EOF
aws s3api put-bucket-policy --bucket $BUCKET --policy file://bucket-policy.json

# 3. Export starten. Zeiten in Millisekunden, darum 000 am Ende.
TASK_ID=$(aws logs create-export-task --task-name app-export \
  --log-group-name $LOG_GROUP \
  --from $(date -d '-24 hours' +%s000) --to $(date +%s000) \
  --destination $BUCKET --destination-prefix app \
  --query taskId --output text)
```

## Prüfen, ob es geht
```bash
aws logs describe-export-tasks --task-id $TASK_ID --query 'exportTasks[0].status.code'
aws s3 ls s3://$BUCKET/app/ --recursive
```
Erwartet: Status `COMPLETED` und `.gz`-Dateien. Lesen: `aws s3 cp s3://$BUCKET/app/… - | zcat | head`.

## Typische Fehler
- `GetBucketAcl call on the given bucket failed` → Bucket Policy fehlt oder Region im Principal falsch.
- `LimitExceededException` → es läuft schon ein Export. Warten oder `aws logs cancel-export-task --task-id $TASK_ID`.
- Export fertig, aber leer → Zeiten in Sekunden statt Millisekunden angegeben, oder Logs zu neu.
- Dauernder Export gewünscht → nicht dafür gedacht. [Subscription Filter](subscription-filter-an-lambda.md) nehmen.

## Aufräumen
```bash
aws s3 rm s3://$BUCKET --recursive
aws s3api delete-bucket --bucket $BUCKET
```

## Mehr dazu
- AWS: [Export nach S3](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/S3Export.html), [in der Konsole](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/S3ExportTasksConsole.html)
- [Policy: Bucket für Log-Export](../../Policy/s3/s3-bucket-policy-logs-export.md)
- [Lifecycle-Regel](../s3/lifecycle-regel.md)
