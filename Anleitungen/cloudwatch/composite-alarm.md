[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Composite Alarm: nur melden, wenn zwei Alarme zutreffen

**Dienst:** CloudWatch, SNS · **Stichwörter:** composite alarm, zusammengesetzter alarm, alarm rule, AND, OR, NOT, put-composite-alarm, weniger fehlalarme, actions suppressor

## Ziel
Eine Mail kommt nur, wenn an einer Instanz **CPU und Netzwerk gleichzeitig** hoch sind.

## Voraussetzungen
- Laufende EC2-Instanz.
- SNS-Topic `app-alarm` mit bestätigtem Mail-Abo: [Topic mit E-Mail](../sns/topic-mit-email-abo.md).
- Alle Alarme im selben Konto und in derselben Region.

## Schritte in der Konsole
1. Zwei normale Alarme **ohne** Benachrichtigung anlegen: `cpu-hoch` und `netz-hoch` ([Anleitung](alarm-mit-sns.md)).
2. CloudWatch → **Alarms** → **All alarms**.
3. Beide Alarme ankreuzen.
4. **Create composite alarm**.
5. Bedingung ersetzen (vorgegeben ist `OR`):
   ```text
   ALARM("cpu-hoch") AND ALARM("netz-hoch")
   ```
6. **Next** → SNS-Topic `app-alarm` wählen → **Next**.
7. Name `server-ueberlastet` → **Next** → **Create composite alarm**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
INSTANZ=i-0123456789abcdef0   # eigene Instance ID
TOPIC_ARN=arn:aws:sns:$AWS_REGION:$KONTO:app-alarm

# 1. Zwei Einzelalarme ohne Aktion
aws cloudwatch put-metric-alarm --alarm-name cpu-hoch \
  --namespace AWS/EC2 --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=$INSTANZ \
  --statistic Average --period 300 --evaluation-periods 1 \
  --threshold 80 --comparison-operator GreaterThanThreshold

aws cloudwatch put-metric-alarm --alarm-name netz-hoch \
  --namespace AWS/EC2 --metric-name NetworkIn \
  --dimensions Name=InstanceId,Value=$INSTANZ \
  --statistic Sum --period 300 --evaluation-periods 1 \
  --threshold 100000000 --comparison-operator GreaterThanThreshold

# 2. Composite Alarm mit Aktion
aws cloudwatch put-composite-alarm --alarm-name server-ueberlastet \
  --alarm-rule 'ALARM("cpu-hoch") AND ALARM("netz-hoch")' \
  --alarm-actions $TOPIC_ARN
```
Auch möglich: `ALARM("a") OR ALARM("b")` und `ALARM("a") AND NOT ALARM("wartung")`.

## Prüfen, ob es geht
```bash
aws cloudwatch set-alarm-state --alarm-name cpu-hoch --state-value ALARM --state-reason Test
aws cloudwatch set-alarm-state --alarm-name netz-hoch --state-value ALARM --state-reason Test
sleep 10
aws cloudwatch describe-alarms --alarm-names server-ueberlastet \
  --alarm-types CompositeAlarm --query 'CompositeAlarms[0].[StateValue,StateReason]'
```
Erwartet: `ALARM` und eine Mail. Mit nur einem Einzelalarm bleibt der Composite Alarm auf `OK`.

## Typische Fehler
- Composite Alarm fehlt in `describe-alarms` → `--alarm-types CompositeAlarm` angeben.
- Trotzdem viele Mails → die Einzelalarme haben noch eigene Aktionen.
- EC2- oder Auto-Scaling-Aktion nicht wählbar → geht nur an normalen Alarmen.
- Fehler beim Anlegen → Alarmname in der Regel falsch geschrieben.
- Einzelalarm lässt sich nicht löschen → zuerst den Composite Alarm löschen.

## Aufräumen
```bash
aws cloudwatch delete-alarms --alarm-names server-ueberlastet
aws cloudwatch delete-alarms --alarm-names cpu-hoch netz-hoch
```

## Mehr dazu
- AWS: [Composite Alarm anlegen](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Create_Composite_Alarm.html), [Alarme kombinieren](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarm-combining.html)
- [Alarm mit Metric Math](alarm-mit-metric-math.md)
