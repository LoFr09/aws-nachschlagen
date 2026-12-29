[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Alarm startet eine hängende Instanz neu

**Dienst:** CloudWatch, EC2 · **Stichwörter:** reboot, recover, neu starten, status check, StatusCheckFailed_Instance, StatusCheckFailed_System, arn:aws:automate, alarm action, ec2 aktion, selbstheilung

## Ziel
AWS prüft jede Instanz laufend (Status Check). Hängt sie 3 Minuten, startet ein Alarm sie neu.

## Voraussetzungen
Laufende Instanz und das Recht `iam:CreateServiceLinkedRole`.

## Schritte in der Konsole
1. EC2 → **Instances** → Instanz ankreuzen.
2. **Actions** → **Monitor and troubleshoot** → **Manage CloudWatch alarms**.
3. **Create an alarm**.
4. **Alarm action** einschalten → **Reboot**.
5. **Group samples by** `Maximum`, **Type of data to sample** **Status check failed: instance**.
6. **Consecutive period** `3`, **Period** `1 Minute`.
7. **Alarm name** `web-neustart` → **Create**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Hardware von AWS defekt | **Recover**, **Status check failed: system**, `2` Perioden (nicht gleich viele wie beim Reboot) |
| Zusätzlich eine Mail | **Alarm notification** einschalten, Topic wählen |
| Unbenutzte Instanz stoppen | **Stop**, **CPU utilization**, `<=` `10` |

## Prüfen
CloudWatch → **Alarms** → **All alarms**: `web-neustart` steht auf `OK`. Im Alarm steht die Aktion Neustart.

## Typische Fehler
- **Recover** wird abgelehnt → geht nur mit **Status check failed: system**.
- Instanz startet immer wieder neu → sie braucht länger zum Starten. Mehr Perioden nehmen.
- `1 Minute` nicht wählbar → an der Instanz **detailed monitoring** einschalten (kostet).
- Webserver ist abgestürzt, kein Neustart → der Check sieht nur das System, nicht die App. Dafür [Health Check am Load Balancer](../elb/health-check-einstellen-und-fehler-finden.md).

## Aufräumen
CloudWatch → Alarm anhaken → **Actions** → **Delete**. Die Instanz kostet weiter.

## Mehr dazu
[CloudWatch einfach erklärt](einfach-erklaert.md) · [Alarm mit SNS](alarm-mit-sns.md) · AWS: [EC2-Aktion](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/UsingAlarmActions.html), [Wiederherstellen](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-recover.html)
