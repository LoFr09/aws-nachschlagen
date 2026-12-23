[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Alarm, wenn jemand eine Security Group ändert

**Dienst:** CloudTrail, CloudWatch, SNS · **Stichwörter:** security group, AuthorizeSecurityGroupIngress, RevokeSecurityGroupIngress, ModifySecurityGroupRules, CreateSecurityGroup, metric filter, alarm, port geöffnet

## Ziel
Bei jeder Änderung an einer Security Group kommt eine Mail.

## Voraussetzungen
Trail schreibt in die Log Group `cloudtrail-logs`: [Trail nach CloudWatch Logs](trail-nach-cloudwatch-logs.md).

## Schritte in der Konsole
1. CloudWatch → **Log groups** → `cloudtrail-logs`.
2. **Actions** → **Create metric filter**.
3. **Filter pattern** (eine Zeile):
   ```text
   { ($.eventName = AuthorizeSecurityGroupIngress) || ($.eventName = AuthorizeSecurityGroupEgress) || ($.eventName = RevokeSecurityGroupIngress) || ($.eventName = RevokeSecurityGroupEgress) || ($.eventName = ModifySecurityGroupRules) || ($.eventName = CreateSecurityGroup) || ($.eventName = DeleteSecurityGroup) }
   ```
4. Weiter wie bei [Alarm bei Root-Anmeldung](alarm-bei-root-anmeldung.md), Schritte 4 bis 11, mit diesen Werten:
   **Filter name** und **Alarm name** `sg-aenderung`, **Metric name** `SgAenderung`. Gibt es das Topic `sicherheit-alarm` schon, dieses wählen. Letzter Klick: **Create alarm**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
LOG_GROUP=cloudtrail-logs
MAIL=alarm@example.com   # eigene Adresse

# 1. Topic und Abo. Danach Link in der Mail anklicken.
TOPIC_ARN=$(aws sns create-topic --name sicherheit-alarm --query TopicArn --output text)
aws sns subscribe --topic-arn $TOPIC_ARN --protocol email --notification-endpoint $MAIL

# 2. Metric Filter
MUSTER='{ ($.eventName = AuthorizeSecurityGroupIngress) || ($.eventName = AuthorizeSecurityGroupEgress) || ($.eventName = RevokeSecurityGroupIngress) || ($.eventName = RevokeSecurityGroupEgress) || ($.eventName = ModifySecurityGroupRules) || ($.eventName = CreateSecurityGroup) || ($.eventName = DeleteSecurityGroup) }'
aws logs put-metric-filter --log-group-name $LOG_GROUP \
  --filter-name sg-aenderung --filter-pattern "$MUSTER" \
  --metric-transformations metricName=SgAenderung,metricNamespace=Sicherheit,metricValue=1

# 3. Alarm
aws cloudwatch put-metric-alarm --alarm-name sg-aenderung \
  --namespace Sicherheit --metric-name SgAenderung \
  --statistic Sum --period 300 --evaluation-periods 1 \
  --threshold 1 --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions $TOPIC_ARN
```

## Prüfen, ob es geht
```bash
# Test-Gruppe anlegen und wieder löschen
VPC_ID=$(aws ec2 describe-vpcs --query 'Vpcs[0].VpcId' --output text)
SG_ID=$(aws ec2 create-security-group --group-name alarm-test \
  --description "Alarm testen" --vpc-id $VPC_ID --query GroupId --output text)
aws ec2 delete-security-group --group-id $SG_ID

# etwa 10 Minuten später
aws cloudwatch describe-alarm-history --alarm-name sg-aenderung \
  --history-item-type StateUpdate --max-items 2 \
  --query 'AlarmHistoryItems[].[Timestamp,HistorySummary]' --output table
```
Erwartet: ein Wechsel nach `ALARM` und eine Mail.

## Typische Fehler
- Kein Alarm nach 2 Minuten → normal, CloudTrail liefert im Schnitt nach etwa 5 Minuten.
- Keine Mail → Abo nicht bestätigt.
- In der Mail steht nicht, wer es war → [Event History](event-history-durchsuchen.md) oder statt Alarm eine [EventBridge-Regel](event-an-eventbridge-weiterleiten.md).
- Muster wird abgelehnt → in der Shell einfache Anführungszeichen nehmen, sonst verschwindet `$.`.

## Aufräumen
```bash
aws cloudwatch delete-alarms --alarm-names sg-aenderung
aws logs delete-metric-filter --log-group-name $LOG_GROUP --filter-name sg-aenderung
# Nur, wenn kein anderer Alarm das Topic braucht
aws sns delete-topic --topic-arn $TOPIC_ARN
```
Dann Log Group und Trail: [Trail nach CloudWatch Logs](trail-nach-cloudwatch-logs.md).

## Mehr dazu
- AWS: [Alarme für CloudTrail-Events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudwatch-alarms-for-cloudtrail.html)
- [Alarm bei Root-Anmeldung](alarm-bei-root-anmeldung.md)
- [Alarm mit SNS](../cloudwatch/alarm-mit-sns.md)
