[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Application Load Balancer mit Target Group und HTTP-Listener anlegen

**Dienst:** Elastic Load Balancing · **Stichwörter:** alb, application load balancer, target group, zielgruppe, listener, port 80, health check, internet-facing, zwei az, register-targets, dns name, lastverteilung

## Ziel
Ein Application Load Balancer (ALB) verteilt Besucher auf mehrere Server (Instanzen).

## Voraussetzungen
- [VPC](../vpc/eigene-vpc-mit-subnetzen-anlegen.md) mit **zwei öffentlichen Subnetzen in zwei Zonen**
- [Firewalls](../ec2/security-group-webserver-ohne-ssh.md): `alb-sg` (80 und 443 von überall), `web-sg` (80 nur von `alb-sg`)
- [Zwei Webserver](../ec2/webserver-mit-user-data-und-imdsv2.md)

## Schritte in der Konsole
**Target Group** (Liste der Ziele):
1. EC2 → **Target Groups** → **Create target group**.
2. **Instances**, Name `web-tg`, HTTP `80`, eigene VPC.
3. **Health check path** (Prüfseite) `/` → **Next**.
4. Server markieren → **Include as pending below** → **Create target group**.

**Load Balancer:**
1. EC2 → **Load Balancers** → **Create load balancer** → **Application Load Balancer** → **Create**.
2. Name `web-alb`, **Internet-facing**, IPv4.
3. **Network mapping:** eigene VPC, zwei Zonen, je das **öffentliche** Subnetz.
4. **Security groups:** `default` entfernen, `alb-sg` wählen.
5. **Listeners and routing:** HTTP 80 → `web-tg` → **Create load balancer**.
6. Warten auf `Active`.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Auto Scaling | keine Server eintragen, das macht die [Gruppe](../auto-scaling/asg-mit-launch-template-hinter-alb.md) |
| Port 8080 | Target Group und `web-sg` auf `8080` |
| nur intern | [Interner ALB](interner-load-balancer.md) |
| HTTPS | [HTTPS-Listener](https-listener-mit-acm-und-umleitung.md) |

## Prüfen
1. `web-tg` → Tab **Targets**: alle `healthy`.
2. **DNS name** mit `http://` neu laden: Server wechselt.

## Typische Fehler
- Seite lädt endlos → `alb-sg` braucht Port 80.
- `502`, `503`, `504` → [Fehlersuche](fehlersuche-502-503-504.md).
- `unhealthy` → [Health Check](health-check-einstellen-und-fehler-finden.md).
- Name beginnt mit `internal-` → ALB neu anlegen, **Internet-facing**.

## Aufräumen
ALB (kostet), Target Group, Server, Firewalls (kurz warten).

## Mehr dazu
[Load Balancer einfach erklärt](einfach-erklaert.md) · [AWS: ALB anlegen](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/create-application-load-balancer.html)
