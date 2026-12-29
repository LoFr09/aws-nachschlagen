[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# RDS-Datenbank Multi-AZ, privat, Passwort in Secrets Manager

**Dienst:** RDS · **Stichwörter:** rds, create database, postgresql, mysql, multi-az, standby, private subnetze, public access no, manage master credentials, secrets manager, verschlüsselung, kms, db instance, create-db-instance

## Ziel
Eine private Datenbank mit Ersatz in einem zweiten Rechenzentrum (Multi-AZ). Das Passwort liegt im Secrets Manager (Tresor für Passwörter).

## Voraussetzungen
[`db-subnets` und `db-sg`](db-subnet-group-und-security-group.md)

## Schritte in der Konsole
1. RDS → **Databases** → **Create database** → **Standard create** → **PostgreSQL**.
2. Template wie verlangt. Bei Multi-AZ: **Create a standby instance**.
3. **DB instance identifier** `webshop-db`, **Master username** `dbadmin`.
4. **Manage master credentials in AWS Secrets Manager**.
5. Klasse, z. B. `db.t3.micro`.
6. Deine VPC, DB subnet group `db-subnets`, **Public access** **No**.
7. Security Group `db-sg` wählen, `default` entfernen.
8. **Enable encryption** an. Einen eigenen Key nur hier wählen.
9. **Additional configuration**: **Initial database name** `webshop`, **Backup retention period** mindestens 1 Tag.
10. **Deletion protection** aus → **Create database**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| MySQL oder MariaDB | Engine in Schritt 1, Port 3306 in `db-sg` |
| zwei lesbare Standbys | **Multi-AZ DB cluster** statt instance |
| Datenbank besteht schon | **Modify** → Multi-AZ → **Continue** → **Apply immediately** |

## Prüfen
Status **Available**, Public access **No**. Reiter **Configuration**: Multi-AZ **Yes**, verschlüsselt, Master Credentials ARN.

## Typische Fehler
- Klasse nicht erlaubt → andere Klasse wählen.
- Falscher Key oder keine Verschlüsselung → nachträglich nicht umstellbar, [neu aus Snapshot](verschluesselung-nachtraeglich-einschalten.md).
- Löschen geht nicht → **Modify** → **Deletion protection** aus.

## Aufräumen
**Actions** → **Delete**, Snapshot und Backups abwählen, `delete me` eintippen. Daten und Secret sind weg. Die Datenbank kostet laufend.

## Mehr dazu
[RDS einfach erklärt](einfach-erklaert.md) · [Verbindung testen](verbindung-von-ec2-testen.md) · [Passwort im Secrets Manager](../secrets-manager/rds-masterpasswort-von-secrets-manager-verwalten.md) · [Policy: Secret lesen](../../Policy/secrets-ssm-kms/secret-lesen.md)
