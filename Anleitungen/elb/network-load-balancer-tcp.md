[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Network Load Balancer für TCP anlegen

**Dienst:** Elastic Load Balancing · **Stichwörter:** network load balancer, nlb, tcp, layer 4, feste ip, elastic ip, cross-zone, client ip, create-load-balancer type network, target group tcp

## Ziel
Ein Network Load Balancer (NLB) verteilt Verbindungen. Nimm ihn für feste IPs oder für alles, was keine Webseite ist (TCP, UDP).

## Voraussetzungen
- [VPC](../vpc/eigene-vpc-mit-subnetzen-anlegen.md) mit zwei öffentlichen Subnetzen
- [Webserver](../ec2/webserver-mit-user-data-und-imdsv2.md) `web-1` und `web-2`, einer pro Zone

## Schritte in der Konsole
1. EC2 → **Security Groups** (Firewall) → **Create security group**: `nlb-sg`, `firma-vpc`, eingehend TCP 80 von `0.0.0.0/0`.
2. `web-sg` → **Edit inbound rules**: TCP 80, Source `nlb-sg`.
3. **Target Groups** (Zielliste) → **Create target group**: **Instances**, `tcp-tg`, **TCP** `80`, `firma-vpc` → **Next**.
4. Beide Server markieren → **Include as pending below** → **Create target group**.
5. **Load Balancers** → **Create load balancer** → **Network Load Balancer** → **Create**.
6. `tcp-nlb`, **Internet-facing**, `firma-vpc`, beide öffentlichen Subnetze.
7. **Security groups:** `nlb-sg`. Später geht das nicht mehr.
8. Listener **TCP** `80` → `tcp-tg` → **Create load balancer**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| feste IPs | bei Schritt 6 pro Zone eine [Elastic IP](../ec2/elastic-ip-zuweisen.md) wählen |
| anderer Port, z. B. 3306 | in Firewalls, Target Group und Listener |
| gleichmässig über Zonen | NLB → **Attributes** → Cross-zone load balancing |
| nach Pfad oder Name | [ALB](alb-mit-target-group-anlegen.md) nehmen |

## Prüfen
1. Nach einigen Minuten: `tcp-tg` → Tab **Targets**: beide `healthy`.
2. DNS name mit `http://` öffnen: Die Seite kommt.

## Typische Fehler
- Ziele `unhealthy` → `web-sg` muss `nlb-sg` erlauben.
- Security Group fehlt → NLB neu anlegen.

## Aufräumen
NLB und Elastic IPs (kosten), Target Group, Regel in `web-sg`, `nlb-sg`.

## Mehr dazu
[Load Balancer einfach erklärt](einfach-erklaert.md) · [AWS: NLB anlegen](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/create-network-load-balancer.html)
