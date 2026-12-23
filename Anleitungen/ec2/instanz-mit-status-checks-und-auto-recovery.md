[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Status Checks lesen und Instanz automatisch wiederherstellen

**Dienst:** EC2 · **Stichwörter:** status check, system status, instance status, StatusCheckFailed_System, auto recovery, recover, ec2:recover, impaired, cloudwatch alarm, selbstheilung, einzelne instanz

## Ziel
Den Zustand von `web-1` lesen. Fällt die Hardware aus, zieht ein CloudWatch-Alarm die Instanz auf einen anderen Host um (Recovery) und schickt eine Mail.

## Voraussetzungen
- Eine laufende Instanz `web-1`, **nicht** in einer Auto Scaling Group: [webserver-mit-user-data-und-imdsv2.md](webserver-mit-user-data-und-imdsv2.md)
- SNS-Topic `bestellungen-alarm` mit bestätigtem Mail-Abo: [../sns/topic-mit-email-abo.md](../sns/topic-mit-email-abo.md)

| Check | Wer behebt es? |
|---|---|
| System status | AWS (Host, Strom, Netz). Recovery hilft. |
| Instance status | Du (Betriebssystem, Speicher voll). Recovery hilft nicht. |

## Schritte in der Konsole
1. EC2 → **Instances** → `web-1` → Tab **Status and alarms**: Checks lesen.
2. **Actions** → **Instance settings** → **Change auto-recovery behavior** → **Default (On)** → **Save**.
3. **Actions** → **Monitor and troubleshoot** → **Manage CloudWatch alarms** → **Create an alarm**.
4. **Alarm notification:** Topic `bestellungen-alarm`.
5. **Alarm action** einschalten → **Recover**.
6. **Type of data to sample:** Status check failed: system.
7. **Consecutive period** `2`, **Period** 1 Minute (sonst 5 Minuten) → **Create**.

## Schritte mit der CLI
```bash
INSTANCE_ID=$(aws ec2 describe-instances \
  --filters Name=tag:Name,Values=web-1 Name=instance-state-name,Values=running \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)
TOPIC_ARN=arn:aws:sns:eu-central-1:111122223333:bestellungen-alarm

# Eingebaute Auto-Recovery (ist normalerweise schon an)
aws ec2 modify-instance-maintenance-options --instance-id "$INSTANCE_ID" --auto-recovery default

# Alarm: 2 Minuten System-Check kaputt → wiederherstellen und Mail
aws cloudwatch put-metric-alarm --alarm-name web-1-recover \
  --namespace AWS/EC2 --metric-name StatusCheckFailed_System \
  --dimensions Name=InstanceId,Value="$INSTANCE_ID" \
  --statistic Maximum --period 60 --evaluation-periods 2 \
  --threshold 1 --comparison-operator GreaterThanOrEqualToThreshold \
  --alarm-actions arn:aws:automate:eu-central-1:ec2:recover "$TOPIC_ARN"
```

## Prüfen, ob es geht
```bash
aws ec2 describe-instance-status --instance-ids "$INSTANCE_ID" \
  --query 'InstanceStatuses[0].[SystemStatus.Status,InstanceStatus.Status]' --output text
aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].MaintenanceOptions.AutoRecovery' --output text
aws cloudwatch describe-alarms --alarm-names web-1-recover \
  --query 'MetricAlarms[0].[StateValue,AlarmActions]'
```
Erwartet: `ok ok`, `default` und nach einigen Minuten der Alarm im Zustand `OK` mit beiden Aktionen. Einen echten Hardware-Ausfall kannst du nicht auslösen.

## Typische Fehler
- Alarm mit Recover lässt sich nicht anlegen → Instanztyp unterstützt es nicht. Passende Typen: `aws ec2 describe-instance-types --filters Name=auto-recovery-supported,Values=true --query 'InstanceTypes[].InstanceType'`.
- Recover auf `StatusCheckFailed_Instance` geht nicht → `StatusCheckFailed_System` nehmen.
- Instance Check `impaired` → Instanz neu starten, System-Log lesen.
- Status `initializing` → Instanz ist neu, ein paar Minuten warten.

## Aufräumen
```bash
aws cloudwatch delete-alarms --alarm-names web-1-recover
```
Die Instanz kostet, solange sie läuft. Nur zum Üben angelegt: Instanz und Topic löschen.

## Mehr dazu
- [AWS: Status Checks](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-system-instance-status-check.html)
- [AWS: Recovery mit CloudWatch](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/cloudwatch-recovery.html)
- [AWS: Vereinfachte Auto-Recovery](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-configuration-recovery.html)
- [Alarm startet Instanz neu](../cloudwatch/alarm-startet-instanz-neu.md)
