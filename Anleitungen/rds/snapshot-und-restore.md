[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Manuellen Snapshot erstellen und daraus wiederherstellen

**Dienst:** RDS · **Stichwörter:** rds, snapshot, db snapshot, backup, sicherung, restore, wiederherstellen, restore from snapshot, neue instanz, create-db-snapshot, restore-db-instance-from-db-snapshot

## Ziel
Einen manuellen Snapshot von `webshop-db` anlegen und daraus eine neue Instanz `webshop-db-restore` in denselben privaten Subnetzen und mit derselben Security Group starten.

## Voraussetzungen
- DB `webshop-db` mit Status available, siehe [datenbank-multi-az-mit-secrets-manager.md](datenbank-multi-az-mit-secrets-manager.md).
- Subnet Group `db-subnets` und `db-sg`, siehe [db-subnet-group-und-security-group.md](db-subnet-group-und-security-group.md).

## Schritte in der Konsole
1. RDS → Snapshots → Take snapshot. DB instance `webshop-db` wählen, Snapshot name `webshop-db-snap-1` → Take snapshot. Die DB muss dafür available sein.
2. In der Liste Manual snapshots warten, bis der Status von Creating auf Available wechselt.
3. Snapshot wählen → Actions → Restore snapshot.
4. DB instance identifier `webshop-db-restore`. Ein Restore legt immer eine **neue** Instanz an, in eine bestehende geht es nicht.
5. VPC, DB subnet group `db-subnets`, Public access No, VPC security group `db-sg` (die `default`-SG entfernen), Multi-AZ und Klasse wie beim Original setzen. Laut Doku nimmt RDS sonst Default-VPC, Default-Subnet-Group, Default-SG und die Default-Parameter-Group.
6. Restore DB instance.

## Schritte mit der CLI
```bash
DB_ID=webshop-db
SNAP_ID=webshop-db-snap-1
NEU_ID=webshop-db-restore
DB_SG=sg-0ccccccccccccccc

# 1. Snapshot anlegen und warten
aws rds create-db-snapshot --db-instance-identifier $DB_ID --db-snapshot-identifier $SNAP_ID
aws rds wait db-snapshot-available --db-snapshot-identifier $SNAP_ID

# 2. Neue Instanz aus dem Snapshot: Netzwerk ausdruecklich angeben
aws rds restore-db-instance-from-db-snapshot \
  --db-instance-identifier $NEU_ID \
  --db-snapshot-identifier $SNAP_ID \
  --db-subnet-group-name db-subnets \
  --vpc-security-group-ids $DB_SG \
  --db-instance-class db.t3.micro \
  --no-publicly-accessible \
  --multi-az
aws rds wait db-instance-available --db-instance-identifier $NEU_ID

# 3. Passwort wieder von Secrets Manager verwalten lassen (beim Restore geht das laut Doku nur bei Oracle direkt)
aws rds modify-db-instance --db-instance-identifier $NEU_ID \
  --manage-master-user-password --apply-immediately
```

## Prüfen, ob es geht
```bash
aws rds describe-db-snapshots --db-snapshot-identifier webshop-db-snap-1 \
  --query 'DBSnapshots[0].[Status,SnapshotType]' --output text
# erwartet: available  manual

aws rds describe-db-instances --db-instance-identifier webshop-db-restore --query 'DBInstances[0].{
  Status:DBInstanceStatus, SubnetGroup:DBSubnetGroup.DBSubnetGroupName,
  SG:VpcSecurityGroups[].VpcSecurityGroupId, Public:PubliclyAccessible, MultiAZ:MultiAZ,
  Encrypted:StorageEncrypted, Endpoint:Endpoint.Address}'
# erwartet: available, db-subnets, nur db-sg, Public false, Encrypted wie beim Original
```
Inhaltlich prüfen: Von der EC2 mit dem neuen Endpunkt verbinden und eine Tabelle abfragen, die vor dem Snapshot existierte (siehe [verbindung-von-ec2-testen.md](verbindung-von-ec2-testen.md)).

## Typische Fehler
- Restore mit dem Namen der alten DB scheitert → Identifier existiert schon → neuen Namen wählen, oder alte DB vorher löschen.
- Neue DB hängt an der `default`-SG oder in der Default-VPC → beim Restore nicht angegeben, RDS nimmt dann die Defaults → `--db-subnet-group-name` und `--vpc-security-group-ids` immer setzen.
- App findet die neue DB nicht → neuer Endpunkt-Name → Endpunkt in der App bzw. im Secret anpassen.
- Snapshot-Status bleibt creating → Snapshot läuft noch → `wait db-snapshot-available`.
- Snapshot kostet nach der Übung weiter → manuelle Snapshots laufen laut Doku nie ab, sie gelten nicht für die Backup-Aufbewahrungsfrist → selbst löschen.
- Eigene Parameter fehlen nach dem Restore → RDS hängt die Default-Parameter-Group an → beim Restore die eigene Parameter Group angeben.
- Restore mit kleinerem Storage scheitert → Storage lässt sich beim Restore nicht verkleinern, Vergrössern nur um mindestens 10 Prozent → Wert anpassen.

## Aufräumen
1. Wiederhergestellte DB löschen: `aws rds delete-db-instance --db-instance-identifier webshop-db-restore --skip-final-snapshot --delete-automated-backups`.
2. Manuellen Snapshot löschen: `aws rds delete-db-snapshot --db-snapshot-identifier webshop-db-snap-1`.

## Passende Policys
- [../../Policy/rds/rds-snapshot.md](../../Policy/rds/rds-snapshot.md)
