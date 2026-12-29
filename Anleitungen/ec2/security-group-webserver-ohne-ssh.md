[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Security Group für einen Webserver ohne SSH anlegen

**Dienst:** EC2 · **Stichwörter:** security group, sg, port 80, port 443, kein ssh, port 22, inbound, eingehend, firewall, source group, alb, webserver

## Ziel
Eine Security Group ist die Firewall eines Servers. Nur Webverkehr darf hinein. Port 22 (SSH) bleibt zu, du verwaltest ihn mit [Session Manager](../ssm/session-manager-statt-ssh.md).

## Voraussetzungen
Eine [VPC](../vpc/eigene-vpc-mit-subnetzen-anlegen.md) (eigenes Netz).

## Schritte in der Konsole
1. EC2 → Network & Security → **Security Groups** → **Create security group**.
2. **Security group name:** `web-sg`, **Description:** `HTTP fuer Webserver`.
3. **VPC:** deine eigene wählen.
4. **Inbound rules** (eingehend) → **Add rule**: Type `HTTP`, Source `Anywhere-IPv4`.
5. **Outbound rules** (ausgehend) so lassen.
6. **Create security group**.
7. Bei der Instanz: **Actions** → **Security** → **Change security groups** → `web-sg`.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| HTTPS | weitere Regel, Type `HTTPS` |
| Load Balancer davor | `alb-sg` mit HTTP und HTTPS von überall, bei `web-sg` Source `alb-sg` |
| nur von meinem PC | Source `My IP` |
| Datenbank nur vom Webserver | Port der Datenbank, Source `web-sg` |
| nur aus dem Firmennetz | Source `Custom`, z. B. `203.0.113.0/24` |

## Prüfen
1. Security Group → Tab **Inbound rules**: Port 80 ist da, Port 22 nicht.
2. Die Webseite öffnet sich im Browser.

## Typische Fehler
- Seite lädt endlos → Port 80 fehlt, oder die Instanz hat eine andere Gruppe.
- Gruppe nicht in der Auswahl → Sie liegt in der falschen VPC. Neu anlegen.
- Instanz hat `default` → Schritt 7.

## Aufräumen
Zuerst Instanzen und Load Balancer löschen (sie kosten), dann `web-sg`, dann `alb-sg`.

## Mehr dazu
[EC2 einfach erklärt](einfach-erklaert.md) · [Gruppen mit Verweis](../vpc/security-groups-mit-sg-referenz.md) · [Policy: Security Groups](../../Policy/ec2/ec2-security-groups-in-einer-vpc.md) · [AWS: Security Groups](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security-groups.html)
