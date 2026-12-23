[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Alarm, wenn sich der Root-Benutzer anmeldet

**Dienst:** CloudTrail, CloudWatch, SNS · **Stichwörter:** root login, root user, ConsoleLogin, metric filter, alarm, sicherheit, userIdentity.type, signin, sns mail, test-metric-filter

## Ziel
Bei jeder Anmeldung mit dem Root-Benutzer kommt eine Mail.

## Voraussetzungen
Trail für **alle Regionen**, der in die Log Group `cloudtrail-logs` schreibt: [Trail nach CloudWatch Logs](trail-nach-cloudwatch-logs.md). Ein Trail nur für Frankfurt sieht Root-Anmeldungen nicht.

## Schritte in der Konsole
1. CloudWatch → **Log groups** → `cloudtrail-logs`.
2. **Actions** → **Create metric filter**.
3. **Filter pattern:**
   ```text
   { ($.eventName = "ConsoleLogin") && ($.userIdentity.type = "Root") }
   ```
4. **Next**. **Filter name** `root-anmeldung`, **Metric namespace** `Sicherheit`, **Metric name** `RootAnmeldung`, **Metric value** `1`.
5. **Next** → **Create metric filter**.
6. Reiter **Metric filters** → Filter ankreuzen → **Create alarm**.
7. **Statistic** `Sum`, **Period** `5 minutes`, **Greater/Equal** `1`.
8. **Additional configuration** → **Missing data treatment** → **Treat missing data as good** → **Next**.
9. **In alarm** → **Create new topic** `sicherheit-alarm`, deine Mail eintragen → **Create topic** → **Next**.
10. **Alarm name** `root-anmeldung` → **Next** → **Create alarm**.
11. Link in der Bestätigungsmail anklicken.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
LOG_GROUP=cloudtrail-logs
MAIL=alarm@example.com   # eigene Adresse

# 1. Topic und Abo. Danach Link in der Mail anklicken.
TOPIC_ARN=$(aws sns create-topic --name sicherheit-alarm --query TopicArn --output text)
aws sns subscribe --topic-arn $TOPIC_ARN --protocol email --notification-endpoint $MAIL

# 2. Metric Filter
MUSTER='{ ($.eventName = "ConsoleLogin") && ($.userIdentity.type = "Root") }'
aws logs put-metric-filter --log-group-name $LOG_GROUP \
  --filter-name root-anmeldung --filter-pattern "$MUSTER" \
  --metric-transformations metricName=RootAnmeldung,metricNamespace=Sicherheit,metricValue=1

# 3. Alarm
aws cloudwatch put-metric-alarm --alarm-name root-anmeldung \
  --namespace Sicherheit --metric-name RootAnmeldung \
  --statistic Sum --period 300 --evaluation-periods 1 \
  --threshold 1 --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions $TOPIC_ARN
```

## Prüfen, ob es geht
Ohne echte Root-Anmeldung:
```bash
# Muster testen
aws logs test-metric-filter --filter-pattern "$MUSTER" \
  --log-event-messages '{"eventName":"ConsoleLogin","userIdentity":{"type":"Root"}}' \
  --query 'length(matches)'

# Mail testen
aws cloudwatch set-alarm-state --alarm-name root-anmeldung \
  --state-value ALARM --state-reason Test
```
Erwartet: `1`, danach eine Mail.

## Typische Fehler
- Keine Mail → Abo nicht bestätigt, in SNS steht `Pending confirmation`.
- Echte Anmeldung löst nichts aus → Trail gilt nur für eine Region.
- Alarm bleibt `INSUFFICIENT_DATA` → `--treat-missing-data notBreaching` fehlt.
- Alte Anmeldungen zählen nicht → normal, Metric Filter wirken nur auf neue Logs.

## Aufräumen
```bash
aws cloudwatch delete-alarms --alarm-names root-anmeldung
aws logs delete-metric-filter --log-group-name $LOG_GROUP --filter-name root-anmeldung
aws sns delete-topic --topic-arn $TOPIC_ARN
```
Dann Log Group und Trail: [Trail nach CloudWatch Logs](trail-nach-cloudwatch-logs.md).

## Mehr dazu
- AWS: [Alarme für CloudTrail-Events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html), [Anmelde-Events und ihre Region](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-aws-console-sign-in-events.html)
- [Metric Filter aus Logs](../cloudwatch/metric-filter-aus-logs.md)
- [Alarm bei Security-Group-Änderung](alarm-bei-security-group-aenderung.md)
