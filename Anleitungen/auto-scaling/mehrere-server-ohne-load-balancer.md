[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Mehrere Server ohne Load Balancer

## Ziel
Es laufen immer 2 Server (Instanzen). Fällt einer aus, startet AWS einen neuen. Das passt für Server, die ihre Arbeit selbst holen (Worker).

## Voraussetzungen
- [VPC](../vpc/eigenes-netz-erstellen-vpc-mit-subnetzen.md) mit zwei privaten Subnetzen, für Internet ein [NAT Gateway](../vpc/internet-fuer-private-server-nat-gateway.md)
- [Rolle `web-ec2-rolle`](../iam/server-darf-auf-aws-zugreifen-rolle-fuer-ec2.md) mit `AmazonSSMManagedInstanceCore`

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
| mehr Server bei voller Queue | [Nach Queue skalieren](mehr-server-bei-voller-queue.md) |
| Webseite | [Mit Load Balancer](mehrere-server-hinter-einem-load-balancer.md) |

## Prüfen
1. Tab **Instance management**: 2 Instanzen `InService` und `Healthy`.
2. Eine beenden: Nach einigen Minuten sind es wieder 2.

## Typische Fehler
- Keine Instanz startet → [Fehlersuche](hilfe-es-starten-keine-server.md).
- Installation scheitert → NAT Gateway fehlt.
- Programm abgestürzt, Server bleibt → Instanz selbst beenden, dann kommt eine neue.

## Aufräumen
Zuerst die Gruppe löschen (Server kosten), dann Launch Template und `worker-sg`.

## Mehr dazu
[Auto Scaling einfach erklärt](einfach-erklaert.md) · [AWS: Gruppe anlegen](https://docs.aws.amazon.com/autoscaling/ec2/userguide/create-asg-launch-template.html)

---

**Dienst:** EC2 Auto Scaling · **Stichwörter:** auto scaling group, asg, ohne load balancer, worker, selbstheilung, feste anzahl, health check ec2, create-auto-scaling-group, launch template, min max desired
