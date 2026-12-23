[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# RDS-Datenbank Multi-AZ, privat, Passwort in Secrets Manager

**Dienst:** RDS · **Stichwörter:** rds, create database, postgresql, mysql, multi-az, standby, private subnetze, public access no, manage master credentials, secrets manager, verschlüsselung, kms, db instance, create-db-instance

## Ziel
Eine PostgreSQL- (oder MySQL-)Instanz in den privaten Subnetzen, nicht öffentlich, mit Standby in einer zweiten AZ, verschlüsselt, Masterpasswort von RDS in Secrets Manager verwaltet.

## Voraussetzungen
- DB Subnet Group `db-subnets` und Security Group `db-sg`, siehe [db-subnet-group-und-security-group.md](db-subnet-group-und-security-group.md).
- Optional eigener KMS-Key für Storage und Secret, siehe [../kms/eigenen-key-mit-alias-und-rotation.md](../kms/eigenen-key-mit-alias-und-rotation.md).
- Details zur Secret-Verwaltung und Rotation: [../secrets-manager/rds-masterpasswort-von-secrets-manager-verwalten.md](../secrets-manager/rds-masterpasswort-von-secrets-manager-verwalten.md).

## Schritte in der Konsole
1. RDS → Create database. Breadcrumb lesen: RDS, nicht Aurora-Cluster, nicht DAX.
2. Standard create. Engine type: PostgreSQL (oder MySQL). Engine-Version: Standard lassen, wenn nichts verlangt ist.
3. Template wie verlangt. Bei Availability and durability bzw. Multi-AZ deployment: **Create a standby instance** (Multi-AZ DB instance). Nicht den Multi-AZ DB *cluster* wählen, wenn nur «Multi-AZ» verlangt ist.
4. DB instance identifier `webshop-db`. Master username `dbadmin`.
5. Credentials management: **Manage master credentials in AWS Secrets Manager**. KMS-Key für das Secret: Standard oder eigener Key (lässt sich später nicht mehr ändern).
6. DB instance class: klein, wie verlangt (z. B. eine burstable Klasse). Storage: Standard lassen, wenn nichts verlangt ist.
7. Connectivity: deine VPC. DB subnet group: Choose existing → `db-subnets`. Public access: **No**.
8. VPC security group (firewall): Choose existing → `db-sg`. Die `default`-SG aus der Auswahl entfernen.
9. Encryption: Enable encryption. AWS KMS key: aktiv den eigenen Key wählen, wenn verlangt (vorausgewählt ist `aws/rds`).
10. Additional configuration: Initial database name, Backup retention period (mindestens 1 Tag, sonst keine automatischen Backups), Deletion protection nach Aufgabe. Für Übungen Deletion protection aus, sonst lässt sich die DB nicht löschen.
11. Tags setzen. Create database. Das Anlegen dauert mehrere Minuten.

## Schritte mit der CLI
```bash
DB_ID=webshop-db
DB_SG=sg-0ccccccccccccccc     # db-sg aus der vorherigen Anleitung
KMS_KEY=alias/firma-reports    # nur wenn eigener Key verlangt

# 0. Passt die Klasse fuer Multi-AZ? (Klasse nach Aufgabe einsetzen)
aws rds describe-orderable-db-instance-options --engine postgres --db-instance-class db.t3.micro \
  --query 'OrderableDBInstanceOptions[].[EngineVersion,MultiAZCapable]' --output text | head

# 1. DB anlegen
aws rds create-db-instance \
  --db-instance-identifier $DB_ID \
  --engine postgres \
  --db-instance-class db.t3.micro \
  --allocated-storage 20 \
  --master-username dbadmin \
  --manage-master-user-password \
  --db-subnet-group-name db-subnets \
  --vpc-security-group-ids $DB_SG \
  --no-publicly-accessible \
  --multi-az \
  --storage-encrypted --kms-key-id $KMS_KEY \
  --backup-retention-period 1 \
  --db-name webshop \
  --no-deletion-protection \
  --tags Key=Project,Value=webshop
# MySQL: --engine mysql. Ohne eigenen Key: --kms-key-id weglassen.
# Eigener Key fuer das Secret: --master-user-secret-kms-key-id $KMS_KEY

# 2. Warten, bis die DB "available" ist (dauert mehrere Minuten)
aws rds wait db-instance-available --db-instance-identifier $DB_ID
```
Bei einer bestehenden Single-AZ-DB Multi-AZ nachträglich einschalten:
```bash
aws rds modify-db-instance --db-instance-identifier webshop-db --multi-az --apply-immediately
```

## Prüfen, ob es geht
```bash
aws rds describe-db-instances --db-instance-identifier webshop-db --query 'DBInstances[0].{
  Status:DBInstanceStatus, MultiAZ:MultiAZ, Public:PubliclyAccessible,
  AZ:AvailabilityZone, StandbyAZ:SecondaryAvailabilityZone,
  SubnetGroup:DBSubnetGroup.DBSubnetGroupName, SG:VpcSecurityGroups[].VpcSecurityGroupId,
  Encrypted:StorageEncrypted, Secret:MasterUserSecret.SecretArn,
  Endpoint:Endpoint.Address}'
# erwartet: Status "available", MultiAZ true, Public false, zwei verschiedene AZs,
# SubnetGroup "db-subnets", nur db-sg, Encrypted true, Secret-ARN mit "rds!db-..."
```
In der Konsole: DB öffnen → Configuration zeigt Multi-AZ Yes und Master Credentials ARN.

## Typische Fehler
- Fehler, die Klasse unterstütze Multi-AZ oder die Version nicht → Klasse/Version passen nicht → mit `describe-orderable-db-instance-options` eine passende wählen.
- DB landet in der Default-Subnet-Group → `db-subnets` nicht gewählt oder im falschen Dienst angelegt → `aws rds modify-db-instance --db-instance-identifier webshop-db --db-subnet-group-name db-subnets --apply-immediately`. Laut CLI-Hilfe gibt das einen Unterbruch während der Änderung.
- `default`-SG hängt zusätzlich dran → in der Konsole nicht entfernt → per Modify nur `db-sg` lassen.
- Storage mit `aws/rds` statt eigenem Key → Key-Feld nicht angefasst → `modify-db-instance` hat keine Option für den KMS-Key, also DB neu anlegen oder Snapshot mit `copy-db-snapshot --kms-key-id` auf den eigenen Key kopieren und daraus wiederherstellen.
- Zusätzlich ein Aurora-Cluster `database-1` entstanden → falscher Assistent → löschen, sonst Punktabzug und Kosten.
- Löschen scheitert → Deletion protection an → per Modify ausschalten.

## Aufräumen
```bash
# 1. Deletion protection aus, falls an
aws rds modify-db-instance --db-instance-identifier webshop-db --no-deletion-protection --apply-immediately
# 2. Loeschen ohne finalen Snapshot, automatische Backups mit weg
aws rds delete-db-instance --db-instance-identifier webshop-db --skip-final-snapshot --delete-automated-backups
aws rds wait db-instance-deleted --db-instance-identifier webshop-db
```
Das von RDS verwaltete Secret wird mit der DB gelöscht. Danach Subnet Group und Security Group (siehe [db-subnet-group-und-security-group.md](db-subnet-group-und-security-group.md)), manuelle Snapshots separat (siehe [snapshot-und-restore.md](snapshot-und-restore.md)).

## Passende Policys
- [../../Policy/rds/rds-start-stop.md](../../Policy/rds/rds-start-stop.md)
- [../../Policy/rds/rds-iam-auth.md](../../Policy/rds/rds-iam-auth.md)
- [../../Policy/secrets-ssm-kms/secret-lesen.md](../../Policy/secrets-ssm-kms/secret-lesen.md)
- [../../Policy/secrets-ssm-kms/kms-key-nutzen.md](../../Policy/secrets-ssm-kms/kms-key-nutzen.md)
