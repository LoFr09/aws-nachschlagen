[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Alarm startet eine hängende Instanz neu

**Dienst:** CloudWatch, EC2 · **Stichwörter:** reboot, recover, neu starten, status check, StatusCheckFailed_Instance, StatusCheckFailed_System, arn:aws:automate, alarm action, ec2 aktion, selbstheilung

## Ziel
Fällt der Instance Status Check 3 Minuten lang aus, startet AWS die Instanz neu. Bei defekter Hardware zieht sie auf andere Hardware um.

## Voraussetzungen
- Laufende EC2-Instanz.
- Recht `iam:CreateServiceLinkedRole` (nur beim ersten Mal).

| Problem | Metrik | Aktion |
|---|---|---|
| Betriebssystem hängt | `StatusCheckFailed_Instance` | `reboot` |
| AWS-Hardware defekt | `StatusCheckFailed_System` | `recover` |

## Schritte in der Konsole
1. EC2 → **Instances** → Instanz ankreuzen.
2. **Actions** → **Monitor and troubleshoot** → **Manage CloudWatch alarms**.
3. **Create an alarm**.
4. **Alarm action** einschalten → **Reboot**.
5. **Group samples by** `Maximum`, **Type of data to sample** **Status check failed: instance**.
6. **Consecutive period** `3`, **Period** `1 Minute`.
7. **Alarm name** `web-neustart` → **Create**.
8. Zweiter Alarm `web-recover`: gleich, aber **Recover**, **Status check failed: system** und `2` Perioden.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
INSTANZ=i-0123456789abcdef0   # eigene Instance ID

# 1. Einmal pro Konto: Rolle für Alarm-Aktionen. Fehler «has been taken» ist in Ordnung.
aws iam create-service-linked-role --aws-service-name events.amazonaws.com

# 2. Betriebssystem hängt: neu starten
aws cloudwatch put-metric-alarm --alarm-name web-neustart \
  --namespace AWS/EC2 --metric-name StatusCheckFailed_Instance \
  --dimensions Name=InstanceId,Value=$INSTANZ \
  --statistic Maximum --period 60 --evaluation-periods 3 \
  --threshold 1 --comparison-operator GreaterThanOrEqualToThreshold \
  --alarm-actions arn:aws:automate:$AWS_REGION:ec2:reboot

# 3. Hardware defekt: auf andere Hardware verschieben
aws cloudwatch put-metric-alarm --alarm-name web-recover \
  --namespace AWS/EC2 --metric-name StatusCheckFailed_System \
  --dimensions Name=InstanceId,Value=$INSTANZ \
  --statistic Maximum --period 60 --evaluation-periods 2 \
  --threshold 1 --comparison-operator GreaterThanOrEqualToThreshold \
  --alarm-actions arn:aws:automate:$AWS_REGION:ec2:recover
```
Zusätzlich eine Mail: ARN des SNS-Topics mit Leerzeichen hinter der Reboot-ARN anhängen.

## Prüfen, ob es geht
Achtung, das startet die Instanz wirklich neu.
```bash
aws cloudwatch set-alarm-state --alarm-name web-neustart \
  --state-value ALARM --state-reason Test
sleep 30
aws cloudwatch describe-alarm-history --alarm-name web-neustart \
  --history-item-type Action --max-items 1 \
  --query 'AlarmHistoryItems[].HistorySummary'
```
Erwartet: ein Eintrag, dass die Aktion erfolgreich war. Auf der Instanz zeigt `uptime` wenige Minuten.

## Typische Fehler
- Aktion schlägt fehl → Service-Linked Role fehlt (Schritt 1).
- `recover` wird abgelehnt → nur mit `StatusCheckFailed_System` erlaubt.
- Instanz startet immer wieder neu → sie bootet länger als 3 Minuten. `--evaluation-periods` erhöhen.
- `reboot` und `recover` stören sich → nicht gleich viele Perioden nehmen (hier 3 und 2).
- Webserver ist abgestürzt, aber kein Neustart → Status Checks prüfen nur das System, nicht die App. Dafür [ALB mit Health Check](../elb/health-check-einstellen-und-fehler-finden.md).

## Aufräumen
```bash
aws cloudwatch delete-alarms --alarm-names web-neustart web-recover
```

## Mehr dazu
- AWS: [Alarm mit EC2-Aktion](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/UsingAlarmActions.html), [Instanz wiederherstellen](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-recover.html)
- [Alarm mit SNS](alarm-mit-sns.md)
