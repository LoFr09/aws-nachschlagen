[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# DB Subnet Group und Security Group für RDS anlegen

**Dienst:** RDS · **Stichwörter:** rds, db subnet group, subnetzgruppe, private subnetze, zwei az, security group, sg-referenz, nur von app-sg, port 5432, port 3306, postgresql, mysql, datenbank netzwerk

## Ziel
Die Datenbank steht nur in privaten Subnetzen (ohne Weg ins Internet). Nur die App darf sie erreichen.

## Voraussetzungen
- [VPC mit zwei privaten Subnetzen](../vpc/eigene-vpc-mit-subnetzen-anlegen.md) in **zwei verschiedenen AZs** (Rechenzentren).
- [Security Group der App](../vpc/security-groups-mit-sg-referenz.md), hier `app-sg`. Eine Security Group ist die Firewall einer Ressource.

## Schritte in der Konsole
1. VPC → **Security groups** → **Create security group**, Name `db-sg`, deine VPC wählen.
2. **Inbound rules** → **Add rule** → Type **PostgreSQL**, Source **Custom** → `app-sg`.
3. Outbound so lassen → **Create security group**.
4. RDS → **Subnet groups** → **Create DB subnet group**.
5. Name `db-subnets`, Beschreibung, deine VPC.
6. Die zwei AZs wählen, dann nur die zwei **privaten** Subnetze → **Create**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| MySQL, MariaDB oder Aurora MySQL | Type **MYSQL/Aurora** (Port 3306) |
| eigener Port | Type **Custom TCP** mit diesem Port |
| Lambda greift zu | Source: Security Group der Lambda |
| nur ein Adressbereich | Source: der Bereich, z. B. `10.0.1.0/24` |

## Prüfen
1. RDS → **Subnet groups** → `db-subnets`: genau zwei Subnetze, zwei verschiedene AZs.
2. `db-sg` → **Inbound rules**: Port 5432, Source ist `app-sg`.

## Typische Fehler
- Zu wenig AZs → beide Subnetze liegen in derselben AZ. Spalte AZ ansehen.
- Gruppe fehlt beim Anlegen der Datenbank → falsche VPC, oder unter DAX statt RDS angelegt.

## Aufräumen
Zuerst die Datenbank löschen, dann `db-subnets`, dann `db-sg`. Beides kostet nichts.

## Mehr dazu
[RDS einfach erklärt](einfach-erklaert.md) · [Datenbank anlegen](datenbank-multi-az-mit-secrets-manager.md) · [Policy: Security Groups](../../Policy/ec2/ec2-security-groups-in-einer-vpc.md)
