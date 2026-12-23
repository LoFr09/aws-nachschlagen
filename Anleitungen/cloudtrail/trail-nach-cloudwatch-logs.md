[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Trail an CloudWatch Logs senden

**Dienst:** CloudTrail, CloudWatch Logs, IAM · **Stichwörter:** cloudtrail, cloudwatch logs, log group, rolle, CloudTrail_CloudWatchLogs_Role, update-trail, cloud-watch-logs-log-group-arn, InvalidCloudWatchLogsRoleArnException, logs insights

## Ziel
Der Trail `konto-trail` schreibt zusätzlich in die Log Group `cloudtrail-logs`, für Alarme und schnelle Suchen.

## Voraussetzungen
Trail `konto-trail` läuft: [Trail für alle Regionen](trail-fuer-alle-regionen.md).

## Schritte in der Konsole
1. CloudTrail → **Trails** → `konto-trail`.
2. Bei **CloudWatch Logs** auf **Edit**.
3. **Enabled** ankreuzen.
4. **Log group:** **New**, Name `cloudtrail-logs`.
5. **IAM Role:** **New**, Name `cloudtrail-logs-rolle`. Die Policy schreibt CloudTrail selbst.
6. **Save changes**.
7. CloudWatch → **Log groups** → Zeile `cloudtrail-logs`: in der Spalte **Retention** auf **Never expire** klicken → 30 Tage wählen → **Save**. Sonst bleiben die Logs für immer und kosten.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
TRAIL=konto-trail
LOG_GROUP=cloudtrail-logs
ROLLE=cloudtrail-logs-rolle

# 1. Log Group
aws logs create-log-group --log-group-name $LOG_GROUP
aws logs put-retention-policy --log-group-name $LOG_GROUP --retention-in-days 30

# 2. Rolle, die CloudTrail übernehmen darf
cat > trust-cloudtrail.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "cloudtrail.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
aws iam create-role --role-name $ROLLE \
  --assume-role-policy-document file://trust-cloudtrail.json

# 3. Rechte: Stream anlegen und schreiben
cat > logs-schreiben.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["logs:CreateLogStream", "logs:PutLogEvents"],
      "Resource": "arn:aws:logs:${AWS_REGION}:${KONTO}:log-group:${LOG_GROUP}:log-stream:${KONTO}_CloudTrail_${AWS_REGION}*"
    }
  ]
}
EOF
aws iam put-role-policy --role-name $ROLLE \
  --policy-name logs-schreiben --policy-document file://logs-schreiben.json

# 4. Kurz warten, dann mit dem Trail verbinden. Das :* am Ende gehört dazu.
sleep 15
aws cloudtrail update-trail --name $TRAIL \
  --cloud-watch-logs-log-group-arn "arn:aws:logs:${AWS_REGION}:${KONTO}:log-group:${LOG_GROUP}:*" \
  --cloud-watch-logs-role-arn "arn:aws:iam::${KONTO}:role/${ROLLE}"
```

## Prüfen, ob es geht
```bash
aws cloudtrail get-trail-status --name $TRAIL \
  --query '[LatestCloudWatchLogsDeliveryTime,LatestCloudWatchLogsDeliveryError]'
aws logs tail $LOG_GROUP --since 15m | head -3
```
Erwartet nach etwa 5 Minuten: eine Zeit, kein Fehler, und JSON-Zeilen mit `eventName`.

## Typische Fehler
- `InvalidCloudWatchLogsRoleArnException` → Rolle ist noch nicht überall bekannt, 30 Sekunden warten. Sonst Trust Policy prüfen.
- `InvalidCloudWatchLogsLogGroupArnException` → `:*` am Ende der ARN fehlt.
- `LatestCloudWatchLogsDeliveryError` = `Access denied` → Log Group oder Region in der Rollen-Policy falsch.
- Log Group bleibt leer → Trail ist aus: `aws cloudtrail start-logging --name konto-trail`.

## Aufräumen
```bash
# Verbindung lösen. Entfällt, wenn der Trail schon gelöscht ist.
aws cloudtrail update-trail --name $TRAIL \
  --cloud-watch-logs-log-group-arn="" --cloud-watch-logs-role-arn=""
aws iam delete-role-policy --role-name $ROLLE --policy-name logs-schreiben
aws iam delete-role --role-name $ROLLE
aws logs delete-log-group --log-group-name $LOG_GROUP
```

## Mehr dazu
- AWS: [Events an CloudWatch Logs senden](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/send-cloudtrail-events-to-cloudwatch-logs.html)
- [Alarm bei Root-Anmeldung](alarm-bei-root-anmeldung.md)
- [Alarm bei Security-Group-Änderung](alarm-bei-security-group-aenderung.md)
- [Fehlgeschlagene Zugriffe finden](fehlgeschlagene-zugriffe-finden.md)
