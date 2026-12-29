[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Mehrere Server hinter einem Load Balancer

## Ziel
Immer genug Server (Instanzen) laufen, kaputte werden ersetzt. Der Load Balancer (ALB) verteilt die Besucher.

## Voraussetzungen
1. [VPC](../vpc/eigenes-netz-erstellen-vpc-mit-subnetzen.md): zwei öffentliche Subnetze in zwei Zonen, öffentliche IP automatisch
2. [Firewalls `alb-sg` und `web-sg`](../ec2/firewall-fuer-einen-webserver-security-group.md)
3. [Launch Template `web-lt`](../ec2/vorlage-fuer-neue-server-launch-template.md) (Server-Vorlage), einzeln getestet
4. [ALB mit Target Group `web-tg`](../elb/load-balancer-fuer-webseiten-erstellen-alb.md) (Zielliste), **ohne** Instanzen

## Schritte in der Konsole
1. EC2 → Auto Scaling → **Auto Scaling Groups** → **Create Auto Scaling group**.
2. **Name** `web-asg`, **Launch template** `web-lt`, Version `Latest` → **Next**.
3. **Network:** eigene VPC, **beide** öffentlichen Subnetze → **Next**.
4. **Load balancing:** «Attach to an existing load balancer» → `web-tg`.
5. **Health checks:** Elastic Load Balancing health checks einschalten, **Health check grace period** (Schonzeit) `300` → **Next**.
6. **Group size:** Desired `2`, Min `1`, Max `4`.
7. **Monitoring:** Gruppenmetriken einschalten → **Next** → **Next**.
8. Tag `Name` = `web-asg` → **Next** → **Create Auto Scaling group**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| «2 bis 6 Server» | Min `2`, Max `6` |
| mehr Server bei CPU-Last | [Target Tracking](mehr-server-bei-hoher-cpu-target-tracking.md) |

## Prüfen
1. `web-tg` → Tab **Targets**: zwei Ziele, `healthy`.
2. DNS name des ALB mehrmals laden: Die Instance-ID wechselt.
3. Eine Instanz beenden: Bald läuft eine neue.

## Typische Fehler
- Keine Instanz startet → [Fehlersuche](hilfe-es-starten-keine-server.md).
- Ständig neue Instanzen → [Health Check](../elb/hilfe-server-ist-unhealthy-health-check.md).
- Seite lädt endlos → `web-sg` fehlt im Launch Template.

## Aufräumen
Gruppe (samt Instanzen), ALB, Target Group, Launch Template, Firewalls. Instanzen und ALB kosten.

## Mehr dazu
[Auto Scaling einfach erklärt](einfach-erklaert.md) · [AWS: Gruppe anlegen](https://docs.aws.amazon.com/autoscaling/ec2/userguide/create-asg-launch-template.html)

---

**Dienst:** EC2 Auto Scaling · **Stichwörter:** auto scaling group, asg, launch template, alb, target group, min max desired, zwei az, health check type elb, grace period, gruppenmetriken, enable-metrics-collection, selbstheilung
