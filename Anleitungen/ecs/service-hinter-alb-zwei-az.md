[Startseite](../../README.md) · [ECS (Fargate)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Service mit 2 Tasks in 2 AZ hinter einem ALB (Target Type ip)

**Dienst:** ECS · **Stichwörter:** ecs, fargate, service, create-service, desired count, application load balancer, alb, target group, target type ip, awsvpc, security group, assign public ip, zwei az, multi az, listener

## Ziel
Der Service hält 2 Tasks (laufende Container) aktiv. Ein Load Balancer (ALB) verteilt Besucher.

## Voraussetzungen
[Zwei öffentliche Subnetze](../vpc/eigene-vpc-mit-subnetzen-anlegen.md), [Cluster und Task Definition](cluster-und-task-definition-fargate.md)

## Schritte in der Konsole
1. EC2 → **Security Groups**: `webshop-alb-sg`, Inbound HTTP von `0.0.0.0/0`.
2. `webshop-task-sg`, Inbound HTTP von `webshop-alb-sg`.
3. EC2 → **Target Groups** → **Create**: **IP addresses**, `webshop-tg`, HTTP 80, deine VPC, Pfad `/`. Keine Ziele eintragen.
4. EC2 → **Load Balancers** → Application Load Balancer `webshop-alb`: **Internet-facing**, beide Subnetze, `webshop-alb-sg`, HTTP 80 → `webshop-tg`.
5. ECS → `webshop-cluster` → **Services** → **Create**: Launch type FARGATE, Task Definition und Name `webshop-api`, Desired tasks `2`.
6. **Networking**: beide Subnetze, nur `webshop-task-sg`, Public IP **an**.
7. **Load balancing**: vorhandenen ALB, Listener, `webshop-tg`, Container `webshop 80:80` → **Create**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Port 8080 | Schritte 2, 3 und 7 |
| Private Subnetze | Public IP aus, [NAT Gateway](../vpc/nat-gateway-fuer-private-subnetze.md) |
| HTTPS | [Zertifikat am Listener](../elb/https-listener-mit-acm-und-umleitung.md) |
| Startet langsam | **Health check grace period** `60` |

## Prüfen
1. Target Group: zwei Ziele **healthy** in zwei Zonen.
2. DNS-Name des ALB im Browser: Seite erscheint.

## Typische Fehler
- `unhealthy` → Security Group, Port, Pfad.
- Image nicht ladbar → Public IP an.
- ALB heisst `internal-…` → als **Internet-facing** neu anlegen.
- Service-Name blockiert → fehlgeschlagenen CloudFormation-Stack löschen.

## Aufräumen
Service (**Force delete service**), ALB, Target Group, `webshop-task-sg`, `webshop-alb-sg`. Tasks und ALB kosten laufend.

## Mehr dazu
[ECS einfach erklärt](einfach-erklaert.md) · [Fehlersuche](fehlersuche-tasks-stoppen-sofort.md) · [AWS: Service anlegen](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/create-service-console-v2.html)
