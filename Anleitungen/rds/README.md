[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# RDS

Wofür: relationale Datenbank.

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Datenbank entlasten mit einer Read Replica](aufgaben/lesezugriffe-auf-read-replica.md) | read replica, lesereplikat, leselast, nur lesen, replikation, multi-az unterschied, backup retention, replica lag, promote |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [RDS-Datenbank Multi-AZ, privat, Passwort in Secrets Manager](datenbank-multi-az-mit-secrets-manager.md) | rds, create database, postgresql, mysql, multi-az, standby, private subnetze, public access no, manage master credentials, secrets manager, verschlüsselung, kms, db instance, create-db-instance |
| [DB Subnet Group und Security Group für RDS anlegen](db-subnet-group-und-security-group.md) | rds, db subnet group, subnetzgruppe, private subnetze, zwei az, security group, sg-referenz, nur von app-sg, port 5432, port 3306, postgresql, mysql, datenbank netzwerk |
| [Multi-AZ-Failover auslösen und Ausfallzeit messen](failover-ausloesen-und-zeit-messen.md) | rds, failover, multi-az, reboot with failover, force-failover, standby, ausfallzeit, downtime messen, events, multi-az instance failover completed, availability zone wechsel, endpoint |
| [Manuellen Snapshot erstellen und daraus wiederherstellen](snapshot-und-restore.md) | rds, snapshot, db snapshot, backup, sicherung, restore, wiederherstellen, restore from snapshot, neue instanz, create-db-snapshot, restore-db-instance-from-db-snapshot |
| [Verbindung von EC2 zur RDS-Datenbank testen](verbindung-von-ec2-testen.md) | rds, verbindung testen, connect, ec2, psql, mysql client, endpoint, port 5432, port 3306, secrets manager, get-secret-value, session manager, timeout, security group, verification |
