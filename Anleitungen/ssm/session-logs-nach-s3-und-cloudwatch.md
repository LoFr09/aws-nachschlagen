[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Session-Manager-Sitzungen aufzeichnen (S3 und CloudWatch Logs)

**Dienst:** SSM Session Manager, S3, CloudWatch Logs · **Stichwörter:** session logging, sitzung protokollieren, SSM-SessionManagerRunShell, preferences, audit, s3 logging, cloudwatch logging, wer hat was getippt

## Ziel
Alles, was in Session-Manager-Sitzungen getippt und ausgegeben wird, landet im Bucket `firma-session-logs-111122223333` und in der Log Group `/firma/ssm-sessions`.

## Voraussetzungen
- Eine Sitzung lässt sich öffnen: [Session Manager statt SSH](session-manager-statt-ssh.md).
- Name der Instanzrolle.
- Port Forwarding und SSH durch den Tunnel werden **nicht** aufgezeichnet.

## Schritte in der Konsole
1. Bucket, Log Group und Policy der Instanzrolle anlegen (CLI Schritt 1 und 2).
2. Systems Manager → **Session Manager** → **Preferences** → **Edit**.
3. **CloudWatch logging:** **Enable**.
4. **Allow only encrypted CloudWatch log groups** ausschalten (die Log Group hat keinen eigenen KMS-Key).
5. Log Group `/firma/ssm-sessions` wählen.
6. **S3 logging:** **Enable**.
7. Bucket wählen, **S3 key prefix** `sessions`.
8. **Save**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
BUCKET=firma-session-logs-$KONTO
LOG_GROUP=/firma/ssm-sessions
INSTANZROLLE=ec2-ssm-rolle   # Rolle deiner Instanz

# 1. Ziele anlegen
aws s3api create-bucket --bucket $BUCKET \
  --create-bucket-configuration LocationConstraint=$AWS_REGION
aws logs create-log-group --log-group-name $LOG_GROUP
aws logs put-retention-policy --log-group-name $LOG_GROUP --retention-in-days 30

# 2. Die Instanz schreibt die Logs, darum braucht ihre Rolle die Rechte
cat > session-logs-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogStream",
        "logs:PutLogEvents",
        "logs:DescribeLogGroups",
        "logs:DescribeLogStreams"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::${BUCKET}/sessions/*"
    },
    {
      "Effect": "Allow",
      "Action": "s3:GetEncryptionConfiguration",
      "Resource": "*"
    }
  ]
}
EOF
aws iam put-role-policy --role-name $INSTANZROLLE \
  --policy-name session-logs --policy-document file://session-logs-policy.json

# 3. Version der bestehenden Einstellung merken (Fehler = es gibt noch keine)
aws ssm describe-document --name SSM-SessionManagerRunShell \
  --query Document.DefaultVersion --output text > version-vorher.txt

# 4. Neue Einstellung. Der Name SSM-SessionManagerRunShell ist fest.
cat > einstellung.json <<EOF
{
  "schemaVersion": "1.0",
  "description": "Einstellungen Session Manager",
  "sessionType": "Standard_Stream",
  "inputs": {
    "s3BucketName": "${BUCKET}",
    "s3KeyPrefix": "sessions",
    "s3EncryptionEnabled": true,
    "cloudWatchLogGroupName": "${LOG_GROUP}",
    "cloudWatchEncryptionEnabled": false,
    "cloudWatchStreamingEnabled": false
  }
}
EOF

# 5. Einstellung ändern, oder anlegen, falls es noch keine gibt
if [ -s version-vorher.txt ]; then
  VERSION=$(aws ssm update-document --name SSM-SessionManagerRunShell \
    --content file://einstellung.json --document-version '$LATEST' \
    --query DocumentDescription.DocumentVersion --output text)
  aws ssm update-document-default-version \
    --name SSM-SessionManagerRunShell --document-version $VERSION
else
  aws ssm create-document --name SSM-SessionManagerRunShell \
    --document-type Session --content file://einstellung.json
fi
```

## Prüfen, ob es geht
Sitzung öffnen, `whoami` tippen, mit `exit` beenden. Danach:
```bash
aws s3 ls s3://$BUCKET/sessions/
aws logs tail $LOG_GROUP --since 15m
```
Erwartet: eine Datei pro Sitzung und der Text der Sitzung.

## Typische Fehler
- Sitzung startet nicht mehr → «nur verschlüsselt» ist an, aber die Log Group hat keinen KMS-Key. `cloudWatchEncryptionEnabled` auf `false`.
- Keine Logs → Rechte fehlen an der **Instanzrolle**, nicht am Benutzer.
- Private Instanz schreibt nichts → Endpoint für `logs` und `s3` oder NAT Gateway fehlt.
- Änderung wirkt nicht → alte Sitzung beenden und eine neue öffnen.

## Aufräumen
```bash
# Alte Einstellung zurück. Gab es keine: das Dokument löschen.
if [ -s version-vorher.txt ]; then
  aws ssm update-document-default-version --name SSM-SessionManagerRunShell \
    --document-version $(cat version-vorher.txt)
else
  aws ssm delete-document --name SSM-SessionManagerRunShell
fi
aws iam delete-role-policy --role-name $INSTANZROLLE --policy-name session-logs
aws logs delete-log-group --log-group-name $LOG_GROUP
aws s3 rm s3://$BUCKET --recursive
aws s3api delete-bucket --bucket $BUCKET
```

## Mehr dazu
- AWS: [Logs nach S3](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-logging-s3.html), [nach CloudWatch](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-logging-cloudwatch-logs.html), [Einstellung mit der CLI](https://docs.aws.amazon.com/systems-manager/latest/userguide/getting-started-create-preferences-cli.html)
- [Wer hat die Sitzung gestartet? Event History](../cloudtrail/event-history-durchsuchen.md) (`StartSession`)
