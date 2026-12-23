[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Server Access Logs einschalten

**Dienst:** S3 · **Stichwörter:** s3, server access logging, access logs, zugriffsprotokoll, wer hat zugegriffen, logging.s3.amazonaws.com, target bucket, put-bucket-logging, InvalidTargetBucketForLogging

## Ziel
Jeder Zugriff auf `firma-reports` wird in `firma-reports-logs` protokolliert.

## Voraussetzungen
Bucket `firma-reports` vorhanden. Der Log-Bucket muss im selben Konto und in derselben Region liegen, mit SSE-S3 und ohne Object Lock.

## Schritte in der Konsole
1. S3 → **Create bucket**, Name `firma-reports-logs`, Encryption SSE-S3 lassen → **Create bucket**.
2. Bucket `firma-reports` öffnen → Tab **Properties**.
3. **Server access logging** → **Edit** → **Enable**.
4. **Destination bucket**: `firma-reports-logs`, Präfix `zugriffe/`.
5. **Save changes**. Die Konsole ergänzt die Bucket Policy am Log-Bucket selbst.

## Schritte mit der CLI
```bash
KONTO=$(aws sts get-caller-identity --query Account --output text)
QUELLE=firma-reports
LOGS=firma-reports-logs

# 1. Log-Bucket
aws s3api create-bucket --bucket $LOGS --region eu-central-1 \
  --create-bucket-configuration LocationConstraint=eu-central-1

# 2. S3 darf hineinschreiben
cat > log-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "S3ServerAccessLogs",
      "Effect": "Allow",
      "Principal": { "Service": "logging.s3.amazonaws.com" },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::$LOGS/zugriffe/*",
      "Condition": {
        "ArnLike": { "aws:SourceArn": "arn:aws:s3:::$QUELLE" },
        "StringEquals": { "aws:SourceAccount": "$KONTO" }
      }
    }
  ]
}
EOF
aws s3api put-bucket-policy --bucket $LOGS --policy file://log-policy.json

# 3. Logging am Quell-Bucket einschalten
cat > logging.json <<EOF
{ "LoggingEnabled": { "TargetBucket": "$LOGS", "TargetPrefix": "zugriffe/" } }
EOF
aws s3api put-bucket-logging --bucket $QUELLE --bucket-logging-status file://logging.json
```

## Prüfen, ob es geht
```bash
aws s3api get-bucket-logging --bucket $QUELLE
# erwartet: TargetBucket und TargetPrefix

aws s3 ls s3://$QUELLE/                        # Zugriff erzeugen
aws s3 ls s3://$LOGS/zugriffe/ --recursive     # erwartet: Log-Dateien
```
Die ersten Logs kommen oft erst nach Stunden. Bis dahin zählt `get-bucket-logging` als Nachweis.

## Typische Fehler
- Keine Logs nach einem Tag → Policy am Log-Bucket fehlt oder das Präfix passt nicht.
- Logs nicht lesbar → Log-Bucket nutzt SSE-KMS, auf SSE-S3 umstellen.
- Logs wachsen endlos → Quelle und Ziel sind derselbe Bucket, eigenen Log-Bucket nehmen.
- Du brauchst die Zugriffe schnell und lückenlos → [CloudTrail Data Events](../cloudtrail/data-events-fuer-s3.md).

## Aufräumen
```bash
echo '{}' > logging-aus.json
aws s3api put-bucket-logging --bucket $QUELLE --bucket-logging-status file://logging-aus.json
aws s3 rm s3://$LOGS --recursive
aws s3api delete-bucket --bucket $LOGS
```
Bis zu einer Stunde nach dem Ausschalten können noch Logs ankommen.

## Mehr dazu
- [AWS: Server Access Logging einschalten](https://docs.aws.amazon.com/AmazonS3/latest/userguide/enable-server-access-logging.html)
- [Alte Logs löschen mit einer Lifecycle-Regel](lifecycle-regel.md)
