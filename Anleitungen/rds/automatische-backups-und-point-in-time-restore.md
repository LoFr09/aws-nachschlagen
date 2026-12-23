[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Automatische Backups und Point-in-Time-Restore

**Dienst:** RDS · **Stichwörter:** rds, automated backups, automatische sicherung, backup retention period, aufbewahrung, pitr, point-in-time, zeitpunkt wiederherstellen, LatestRestorableTime, restore-db-instance-to-point-in-time

## Ziel
Backups 7 Tage aufbewahren und `webshop-db` auf einen Zeitpunkt zurückholen. Der Restore legt immer eine **neue** DB an.

## Voraussetzungen
- DB `webshop-db` ist **Available**: [datenbank-multi-az-mit-secrets-manager.md](datenbank-multi-az-mit-secrets-manager.md).
- `db-subnets` und `db-sg` vorhanden: [db-subnet-group-und-security-group.md](db-subnet-group-und-security-group.md).
- Die zweite DB kostet, solange sie läuft.

## Schritte in der Konsole
Backups einschalten:
1. RDS → **Databases** → `webshop-db` → **Modify**.
2. **Backup retention period**: `7` → **Continue**.
3. **Apply immediately** → **Modify DB instance**.

Zurückholen:
1. RDS → **Automated backups** → `webshop-db` wählen.
2. **Actions** → **Restore to point in time**.
3. **Latest restorable time** oder **Custom** mit Datum und Zeit (lokale Zeitzone).
4. **DB instance identifier** `webshop-db-pitr`.
5. Subnet Group `db-subnets`, Public access **No**, Security Group `db-sg` → **Restore to point in time**.
6. Warten auf **Available**. Dann `webshop-db-pitr` → **Modify** → **Manage master credentials in AWS Secrets Manager** → **Continue** → **Apply immediately** → **Modify DB instance**.

## Schritte mit der CLI
```bash
DB_ID=webshop-db
NEU_ID=webshop-db-pitr

# 1. Backups auf 7 Tage (0 bis 35, 0 = aus)
aws rds modify-db-instance --db-instance-identifier $DB_ID \
  --backup-retention-period 7 --apply-immediately
aws rds wait db-instance-available --db-instance-identifier $DB_ID

# 2. Security Group und spätesten Zeitpunkt der alten DB holen
DB_SG=$(aws rds describe-db-instances --db-instance-identifier $DB_ID \
  --query 'DBInstances[0].VpcSecurityGroups[0].VpcSecurityGroupId' --output text)
aws rds describe-db-instances --db-instance-identifier $DB_ID \
  --query 'DBInstances[0].LatestRestorableTime' --output text

# 3. Restore in eine neue DB
aws rds restore-db-instance-to-point-in-time \
  --source-db-instance-identifier $DB_ID \
  --target-db-instance-identifier $NEU_ID \
  --use-latest-restorable-time \
  --db-subnet-group-name db-subnets \
  --vpc-security-group-ids $DB_SG \
  --no-publicly-accessible
# Bestimmter Zeitpunkt in UTC statt --use-latest-restorable-time:
#   --restore-time 2026-12-04T10:15:00Z
aws rds wait db-instance-available --db-instance-identifier $NEU_ID

# 4. Passwort der neuen DB in Secrets Manager verwalten
aws rds modify-db-instance --db-instance-identifier $NEU_ID \
  --manage-master-user-password --apply-immediately
```

## Prüfen, ob es geht
```bash
aws rds describe-db-instances --db-instance-identifier $DB_ID \
  --query 'DBInstances[0].BackupRetentionPeriod'
# erwartet: 7

aws rds describe-db-instances --db-instance-identifier $NEU_ID \
  --query 'DBInstances[0].[DBInstanceStatus,DBSubnetGroup.DBSubnetGroupName,Endpoint.Address]' --output text
# erwartet: available, db-subnets, neuer Endpoint
```
Daten prüfen: [Verbindung von EC2 testen](verbindung-von-ec2-testen.md) mit dem neuen Endpoint.

## Typische Fehler
- Zeitpunkt abgelehnt → er liegt nach `LatestRestorableTime`. Die Logs werden alle 5 Minuten gesichert.
- Kein Restore möglich → Retention steht auf 0.
- App zeigt alte Daten → sie nutzt noch den alten Endpoint.
- Eigene Einstellungen fehlen → der Restore nimmt die Default Parameter Group, `--db-parameter-group-name` angeben.

## Aufräumen
```bash
aws rds delete-db-instance --db-instance-identifier $NEU_ID \
  --skip-final-snapshot --delete-automated-backups
aws rds wait db-instance-deleted --db-instance-identifier $NEU_ID
```

## Mehr dazu
- [AWS: Point-in-Time-Restore](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html)
- [AWS: Backup retention period](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.BackupRetention.html)
- [Manueller Snapshot](snapshot-und-restore.md)
