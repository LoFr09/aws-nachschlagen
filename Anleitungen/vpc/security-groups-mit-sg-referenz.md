[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Security Groups für Web- und Datenbankschicht, mit Verweis auf andere Security Group

**Dienst:** VPC · **Stichwörter:** security group, sg, firewall, inbound rule, eingehend, source security group, sg referenz, sg-chaining, alb sg, web sg, db sg, port 80, port 443, port 3306, port 5432, least privilege

## Ziel
Eine Security Group ist die Firewall einer Instanz. Hier darf jeder nur mit dem Nachbarn reden: Internet → Load Balancer → Webserver → Datenbank. Als Quelle steht die Gruppe des Nachbarn, keine IP.

Antworten sind automatisch erlaubt.

## Voraussetzungen
[Eigene VPC](eigene-vpc-mit-subnetzen-anlegen.md).

## Schritte in der Konsole
Jedes Mal: EC2 → **Security Groups** → **Create security group**, Description ausfüllen, **gleiche VPC** wählen.

1. `firma-alb-sg`: Inbound **HTTP**, Source `0.0.0.0/0`.
2. `firma-web-sg`: Inbound **HTTP**, Source **Custom** → `firma-alb-sg` wählen.
3. `firma-db-sg`: Inbound **MySQL/Aurora**, Source **Custom** → `firma-web-sg` wählen.
4. Gruppen zuweisen: Load Balancer, Instanz oder Launch Template, Datenbank.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| HTTPS | bei `firma-alb-sg` zusätzlich **HTTPS** |
| PostgreSQL | Typ **PostgreSQL** (5432) |
| App läuft auf Port 8080 | **Custom TCP** `8080` bei `firma-web-sg` |
| ohne Load Balancer | `firma-web-sg`: Source `0.0.0.0/0` |

## Prüfen
1. `firma-web-sg` → **Inbound rules**: In **Source** steht `sg-…`, keine IP.
2. Die Seite lädt über den Load Balancer, nicht über die IP der Instanz.

## Typische Fehler
- Timeout → Instanz hat noch `default` oder `launch-wizard-1` statt `firma-web-sg`.
- Gruppe nicht wählbar → sie liegt in einer anderen VPC.
- Instanz A erreicht B nicht → bei B steht deine Heim-IP als Quelle statt der Gruppe von A.
- Health Check schlägt fehl → dessen Port auch von `firma-alb-sg` erlauben.

## Aufräumen
Zuerst Instanzen, Load Balancer, Datenbank, dann `firma-db-sg`, `firma-web-sg`, `firma-alb-sg`.

## Mehr dazu
[VPC einfach erklärt](einfach-erklaert.md) · [Policy: Security Groups verwalten](../../Policy/ec2/ec2-security-groups-in-einer-vpc.md)
