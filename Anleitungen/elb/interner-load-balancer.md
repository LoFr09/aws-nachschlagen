[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Internen Application Load Balancer anlegen

**Dienst:** Elastic Load Balancing · **Stichwörter:** internal load balancer, interner alb, scheme internal, private subnetze, backend, app tier, mehrschichtige architektur, nicht aus dem internet erreichbar

## Ziel
Ein interner Load Balancer (ALB) verteilt Anfragen vom Webserver auf die Anwendungsserver dahinter. Aus dem Internet ist er nicht erreichbar.

## Voraussetzungen
- [VPC](../vpc/eigene-vpc-mit-subnetzen-anlegen.md) mit zwei privaten Subnetzen in zwei Zonen
- [Webserver](../ec2/webserver-mit-user-data-und-imdsv2.md) mit `web-sg` (Firewall)
- [Anwendungsserver `app-1`](../ec2/webserver-im-privaten-subnetz-ohne-internet.md) im privaten Subnetz, Port 80

## Schritte in der Konsole
1. EC2 → **Security Groups** → **Create security group**: `app-alb-sg`, `firma-vpc`, eingehend HTTP 80, Source `web-sg`.
2. Security Group von `app-1` → **Edit inbound rules**: HTTP 80, Source `app-alb-sg`.
3. **Target Groups** (Zielliste) → **Create target group**: **Instances**, `app-tg`, HTTP `80`, `firma-vpc` → **Next**.
4. `app-1` markieren → **Include as pending below** → **Create target group**.
5. **Load Balancers** → **Create load balancer** → **Application Load Balancer** → **Create**.
6. `app-alb`, Scheme **Internal**.
7. `firma-vpc`, beide **privaten** Subnetze, `app-alb-sg`.
8. HTTP `80` → `app-tg` → **Create load balancer**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Anwendung auf Port 8080 | Target Group und Firewall von `app-1` auf `8080` |
| Datenbank oder TCP | [NLB](network-load-balancer-tcp.md), Scheme Internal |
| eigener Name, z. B. `app.intern` | [Private Hosted Zone](../route53/private-hosted-zone-mehrere-vpcs.md) |

## Prüfen
1. `app-tg` → Tab **Targets**: `healthy`.
2. Auf dem Webserver (**Session Manager**) zeigt `curl http://DNS-NAME/` die Anwendung. Von deinem PC aus geht es nicht.

## Typische Fehler
- `curl` hängt → `app-alb-sg` muss `web-sg` erlauben.
- `unhealthy` → Firewall von `app-1` muss `app-alb-sg` erlauben.
- Aus dem Internet erreichbar → Falsches Scheme. ALB neu anlegen.

## Aufräumen
ALB (kostet), Target Group, Regel bei `app-1`, dann `app-alb-sg`.

## Mehr dazu
[Load Balancer einfach erklärt](einfach-erklaert.md) · [AWS: Intern und öffentlich](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html)
