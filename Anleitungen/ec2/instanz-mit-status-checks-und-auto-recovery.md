[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Status Checks lesen und Instanz automatisch wiederherstellen

**Dienst:** EC2 · **Stichwörter:** status check, system status, instance status, StatusCheckFailed_System, auto recovery, recover, ec2:recover, impaired, cloudwatch alarm, selbstheilung, einzelne instanz

## Ziel
AWS prüft jeden Server (Instanz) laufend. Fällt die Hardware aus, zieht ein Alarm ihn um (Recovery) und schickt eine Mail.

| Check | Problem bei | Wer behebt es? |
|---|---|---|
| System status | Hardware, Strom, Netz | AWS, Recovery hilft |
| Instance status | Betriebssystem, voller Speicher | Du, Recovery hilft nicht |

## Voraussetzungen
- Instanz `web-1`, **nicht** in einer Auto Scaling Group
- [Mail-Topic `bestellungen-alarm`](../sns/topic-mit-email-abo.md), Abo bestätigt

## Schritte in der Konsole
1. EC2 → **Instances** → `web-1` → Tab **Status and alarms**: Checks lesen.
2. **Actions** → **Instance settings** → **Change auto-recovery behavior** → **Default (On)** → **Save**.
3. **Actions** → **Monitor and troubleshoot** → **Manage CloudWatch alarms** → **Create an alarm**.
4. **Alarm notification:** `bestellungen-alarm`.
5. **Alarm action** einschalten → **Recover**.
6. **Type of data to sample:** Status check failed: system.
7. **Consecutive period** `2`, **Period** 1 Minute → **Create**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Betriebssystem hängt | [Alarm startet Instanz neu](../cloudwatch/alarm-startet-instanz-neu.md) |
| «nach 5 Minuten» | **Consecutive period** `5` |
| kaputte Server ersetzen | [Auto Scaling Group](../auto-scaling/asg-ohne-load-balancer.md) |

## Prüfen
1. Beide Checks sind bestanden.
2. CloudWatch → **Alarms**: Der Alarm steht nach einigen Minuten auf `OK`.

## Typische Fehler
- Recover nicht möglich → Bei Schritt 6 `system` wählen, sonst anderen Instanztyp nehmen.
- Instance status schlägt fehl → Instanz neu starten.
- Status `initializing` → Ein paar Minuten warten.

## Aufräumen
Alarm löschen. Die Instanz kostet, solange sie läuft.

## Mehr dazu
[EC2 einfach erklärt](einfach-erklaert.md) · [AWS: Status Checks](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-system-instance-status-check.html) · [AWS: Recovery](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/cloudwatch-recovery.html)
