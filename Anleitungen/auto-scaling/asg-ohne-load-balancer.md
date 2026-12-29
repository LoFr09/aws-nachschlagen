[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Auto Scaling Group ohne Load Balancer

**Dienst:** EC2 Auto Scaling · **Stichwörter:** auto scaling group, asg, ohne load balancer, worker, selbstheilung, feste anzahl, health check ec2, create-auto-scaling-group, launch template, min max desired

## Ziel
Es laufen immer 2 Server (Instanzen). Fällt einer aus, startet AWS einen neuen. Das passt für Server, die ihre Arbeit selbst holen (Worker).

## Voraussetzungen
- [VPC](../vpc/eigene-vpc-mit-subnetzen-anlegen.md) mit zwei privaten Subnetzen, für Internet ein [NAT Gateway](../vpc/nat-gateway-fuer-private-subnetze.md)
- [Rolle `web-ec2-rolle`](../iam/rolle-fuer-ec2-mit-instance-profile.md) mit `AmazonSSMManagedInstanceCore`

## Schritte in der Konsole
1. EC2 → **Security Groups** (Firewall) → **Create security group**: `worker-sg`, `firma-vpc`, keine eingehende Regel.
2. EC2 → **Launch Templates** (Server-Vorlage) → **Create launch template**: `worker-lt`, Amazon Linux 2023, `t3.micro`, kein Key Pair, `worker-sg`.
3. **Advanced details:** Instance profile `web-ec2-rolle`, Metadata version **V2 only** → **Create launch template**.
4. EC2 → **Auto Scaling Groups** → **Create Auto Scaling group**: `worker-asg`, `worker-lt` → **Next**.
5. `firma-vpc`, beide privaten Subnetze → **Next**.
6. **No load balancer** → **Next**.
7. Desired `2`, Min `2`, Max `4`, **No scaling policies** → **Next** → **Next**.
8. Tag `Name` = `worker-asg` → **Next** → **Create Auto Scaling group**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nur ein Server | Desired, Min, Max `1` |
| mehr Server bei voller Queue | [Nach Queue skalieren](skalierung-nach-queue-laenge.md) |
| Webseite | [Mit Load Balancer](asg-mit-launch-template-hinter-alb.md) |

## Prüfen
1. Tab **Instance management**: 2 Instanzen `InService` und `Healthy`.
2. Eine beenden: Nach einigen Minuten sind es wieder 2.

## Typische Fehler
- Keine Instanz startet → [Fehlersuche](fehlersuche-instanzen-starten-nicht.md).
- Installation scheitert → NAT Gateway fehlt.
- Programm abgestürzt, Server bleibt → Instanz selbst beenden, dann kommt eine neue.

## Aufräumen
Zuerst die Gruppe löschen (Server kosten), dann Launch Template und `worker-sg`.

## Mehr dazu
[Auto Scaling einfach erklärt](einfach-erklaert.md) · [AWS: Gruppe anlegen](https://docs.aws.amazon.com/autoscaling/ec2/userguide/create-asg-launch-template.html)
