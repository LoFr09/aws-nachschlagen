[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Skalieren nach Anfragen pro Instanz (ALBRequestCountPerTarget)

**Dienst:** EC2 Auto Scaling · **Stichwörter:** ALBRequestCountPerTarget, request count per target, anfragen pro ziel, target tracking, ResourceLabel, load balancer, scaling policy

## Ziel
Jeder Server (Instanz) soll etwa 100 Anfragen pro Minute bekommen. Kommen mehr, startet AWS neue Server. Das passt, wenn viele Besucher kommen, die CPU aber wenig zu tun hat.

## Voraussetzungen
[Auto Scaling Group `web-asg`](asg-mit-launch-template-hinter-alb.md) (Server-Gruppe) hinter einem Application Load Balancer, Max grösser als Desired.

## Schritte in der Konsole
1. EC2 → **Auto Scaling Groups** → `web-asg` → Tab **Automatic scaling**.
2. **Create dynamic scaling policy**.
3. **Policy type:** Target tracking scaling, Name `anfragen-100`.
4. **Metric type:** Application Load Balancer request count per target.
5. **Target group** (Zielliste): `web-tg`.
6. **Target value:** `100`.
7. **Instance warmup** (Aufwärmzeit) `120` → **Create**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| «1000 Anfragen pro Server und Minute» | **Target value** `1000` |
| «10 Anfragen pro Sekunde» | mal 60 rechnen: `600` |
| nach CPU | [Target Tracking CPU](target-tracking-cpu.md) |
| nach wartenden Nachrichten | [Nach Queue](skalierung-nach-queue-laenge.md) |

## Prüfen
1. Im Terminal etwa 10 Minuten Anfragen schicken, Abbruch mit Ctrl+C:
```bash
while true; do curl -s -o /dev/null http://DNS-NAME-DES-ALB/; sleep 0.05; done
```
2. Tab **Activity**: «Launching a new EC2 instance» erscheint.

## Typische Fehler
- Fehler beim Anlegen → `web-tg` muss an der Gruppe hängen.
- Keine neuen Server → Max erhöhen oder Zielwert zum Testen senken.
- Immer mehr Server → Zielwert ist zu klein. Er gilt **pro Server und Minute**.
- Gruppe fällt auf 0 → Min auf `1` setzen.

## Aufräumen
Policy löschen. Zusätzliche Server kosten, bis Desired wieder unten ist.

## Mehr dazu
[Auto Scaling einfach erklärt](einfach-erklaert.md) · [AWS: Target Tracking](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html)
