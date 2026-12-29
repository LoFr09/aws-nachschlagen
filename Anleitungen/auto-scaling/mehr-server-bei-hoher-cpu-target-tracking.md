[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Mehr Server bei hoher CPU (Target Tracking)

## Ziel
Du gibst einen Zielwert an, zum Beispiel 50 % CPU. AWS startet oder beendet Server (Instanzen), damit der Durchschnitt dort bleibt. Es funktioniert wie ein Thermostat.

## Voraussetzungen
[Auto Scaling Group `web-asg`](mehrere-server-hinter-einem-load-balancer.md) (Server-Gruppe), Max grösser als Min.

## Schritte in der Konsole
1. EC2 → **Auto Scaling Groups** → `web-asg` → Tab **Automatic scaling**.
2. **Dynamic scaling policies** → **Create dynamic scaling policy**.
3. **Policy type:** Target tracking scaling.
4. **Scaling policy name:** `cpu-50`.
5. **Metric type:** Average CPU utilization.
6. **Target value:** `50`.
7. **Instance warmup** (Aufwärmzeit): `120` → **Create**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| «bei 70 % CPU» | **Target value** `70` |
| nur mehr, nie weniger Server | **Disable scale in** ankreuzen |
| Anfragen pro Server | [Diese Anleitung](mehr-server-bei-vielen-anfragen.md) |
| «ab 60 % einer, ab 80 % zwei mehr» | [Step Scaling](bei-viel-last-gleich-mehrere-server-dazu-step-scaling.md) |

## Prüfen
1. Die Policy steht im Tab **Automatic scaling**.
2. CloudWatch → **Alarms**: Zwei Alarme beginnen mit `TargetTracking-web-asg`. Ohne Last darf `AlarmLow` auf `In alarm` stehen.
3. Echter Test: [Last erzeugen](testen-ob-bei-last-server-dazukommen.md).

## Typische Fehler
- Es kommen keine Server dazu → Max ist erreicht. Max erhöhen.
- Alarm zeigt `Insufficient data` → Einige Minuten warten.
- Alarme von Hand geändert → Nicht tun, AWS verwaltet sie. Nur die Policy ändern.

## Aufräumen
Policy markieren → **Actions** → **Delete**. Die zwei Alarme sollten verschwinden, sonst von Hand löschen. Zusätzliche Server kosten weiter, bis Desired wieder unten ist.

## Mehr dazu
[Auto Scaling einfach erklärt](einfach-erklaert.md) · [Policy: Alarme](../../Policy/cloudwatch/darf-alarme-erstellen.md) · [AWS: Target Tracking](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html)

---

**Dienst:** EC2 Auto Scaling · **Stichwörter:** target tracking, scaling policy, skalierungsrichtlinie, cpu, ASGAverageCPUUtilization, zielwert 50, put-scaling-policy, alarmhigh, alarmlow, scale out, scale in, cloudwatch alarm, CPU-Auslastung
