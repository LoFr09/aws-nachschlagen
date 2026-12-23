[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Log Group mit Aufbewahrung und KMS-Key anlegen

**Dienst:** CloudWatch Logs, KMS · **Stichwörter:** log group, retention, aufbewahrung, never expire, kms, verschlüsselung, associate-kms-key, put-retention-policy, key policy, logs.eu-central-1.amazonaws.com

## Ziel
Die Log Group `/firma/app` löscht Logs nach 30 Tagen und verschlüsselt sie mit dem eigenen Key `alias/app-logs`.

## Voraussetzungen
Rechte für CloudWatch Logs und KMS. Ein eigener KMS-Key kostet laufend.

## Schritte in der Konsole
1. KMS → **Customer managed keys** → **Create key** → **Symmetric**, **Encrypt and decrypt** → Alias `app-logs` → **Next** bis zum Ende → **Finish**.
2. Key öffnen → **Key policy** → **Edit** → Statement `LogsDarfVerschluesseln` (unten) ergänzen → **Save changes**.
3. ARN des Keys kopieren.
4. CloudWatch → **Log groups** → **Create log group**.
5. Name `/firma/app`, **Retention setting** `1 month (30 days)`, **KMS key ARN** einfügen → **Create**.

Bei einer **bestehenden** Log Group geht der Key nur mit der CLI (Schritt 4 unten).

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
LOG_GROUP=/firma/app

# 1. Key Policy: Konto verwaltet, CloudWatch Logs darf verschlüsseln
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
      "Sid": "LogsDarfVerschluesseln",
      "Effect": "Allow",
      "Principal": { "Service": "logs.${AWS_REGION}.amazonaws.com" },
      "Action": [
        "kms:Encrypt",
        "kms:Decrypt",
        "kms:ReEncrypt*",
        "kms:GenerateDataKey*",
        "kms:Describe*"
      ],
      "Resource": "*",
      "Condition": {
        "ArnEquals": {
          "kms:EncryptionContext:aws:logs:arn": "arn:aws:logs:${AWS_REGION}:${KONTO}:log-group:${LOG_GROUP}"
        }
      }
    }
  ]
}
EOF

# 2. Key und Alias
KEY_ARN=$(aws kms create-key --description "App Logs" \
  --policy file://key-policy.json --query KeyMetadata.Arn --output text)
aws kms create-alias --alias-name alias/app-logs --target-key-id $KEY_ARN

# 3. Neue Log Group
aws logs create-log-group --log-group-name $LOG_GROUP --kms-key-id $KEY_ARN
aws logs put-retention-policy --log-group-name $LOG_GROUP --retention-in-days 30

# 4. Nur wenn die Log Group schon besteht: Key nachträglich verbinden
aws logs associate-kms-key --log-group-name $LOG_GROUP --kms-key-id $KEY_ARN
```

## Prüfen, ob es geht
```bash
aws logs describe-log-groups --log-group-name-prefix $LOG_GROUP \
  --query 'logGroups[].[logGroupName,retentionInDays,kmsKeyId]' --output table

# Testeintrag schreiben und lesen
aws logs create-log-stream --log-group-name $LOG_GROUP --log-stream-name test
aws logs put-log-events --log-group-name $LOG_GROUP --log-stream-name test \
  --log-events timestamp=$(date +%s000),message=hallo
sleep 5
aws logs tail $LOG_GROUP --since 5m
```
Erwartet: `30`, die ARN des Keys und die Zeile `hallo`.

## Typische Fehler
- `The specified KMS key does not exist or is not allowed to be used` → Key Policy fehlt, Region im Principal falsch oder Name der Log Group anders.
- Leser bekommen `AccessDenied` → `kms:Decrypt` auf den Key fehlt.
- Retention steht auf `Never expire` → `put-retention-policy` vergessen.
- Alte Logs sind nicht mit dem Key verschlüsselt → er gilt nur für neue Einträge.
- Asymmetrischer Key → geht nicht, nur symmetrische Keys.

## Aufräumen
```bash
aws logs delete-log-group --log-group-name $LOG_GROUP
aws kms delete-alias --alias-name alias/app-logs
aws kms schedule-key-deletion --key-id $KEY_ARN --pending-window-in-days 7
```

## Mehr dazu
- AWS: [Logs mit KMS verschlüsseln](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/encrypt-log-data-kms.html), [Log Groups](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Working-with-log-groups-and-streams.html)
- [Eigener KMS-Key](../kms/eigenen-key-mit-alias-und-rotation.md)
- [Policy: Retention setzen](../../Policy/cloudwatch/logs-retention-setzen.md)
