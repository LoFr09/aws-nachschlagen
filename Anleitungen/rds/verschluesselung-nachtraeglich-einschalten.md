[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Unverschlüsselte Datenbank nachträglich verschlüsseln

**Dienst:** RDS · **Stichwörter:** rds, verschlüsselung, encryption at rest, storage encrypted, kms, unverschlüsselt, nachträglich, snapshot, kms key wechseln, restore-db-instance-from-db-snapshot, aws/rds

## Ziel
Aus der unverschlüsselten `webshop-db` wird eine verschlüsselte DB mit demselben Namen und Endpoint. Direkt einschalten geht nicht, der Weg führt über einen Snapshot in eine neue DB.

## Voraussetzungen
- DB `webshop-db`, Subnet Group `db-subnets`.
- Die Anwendung ist gestoppt. Was nach dem Snapshot geschrieben wird, fehlt in der neuen DB.
- Bis zum Aufräumen laufen und kosten zwei DBs.

## Schritte in der Konsole
1. RDS → **Databases** → `webshop-db` → **Actions** → **Take snapshot**, Name `webshop-db-unverschluesselt`.
2. **Snapshots** → warten auf **Available** → Snapshot markieren → **Actions** → **Restore snapshot**.
3. Name `webshop-db-neu`, Subnet Group `db-subnets`, Public access **No**, Security Group `db-sg`.
4. **Enable encryption** → KMS-Key wählen → **Restore DB instance**.
5. `webshop-db-neu`: **Modify** → **Manage master credentials in AWS Secrets Manager** → **Apply immediately**.
6. Alte DB: **Modify** → **DB instance identifier** `webshop-db-alt` → **Apply immediately**.
7. Neue DB: **Modify** → **DB instance identifier** `webshop-db` → **Apply immediately**.

## Schritte mit der CLI
```bash
ALT=webshop-db
SNAP=webshop-db-unverschluesselt
SNAP_KMS=webshop-db-verschluesselt
KMS_KEY=alias/aws/rds          # oder dein eigener Key, z. B. alias/firma-db

# 1. Einstellungen der alten DB merken
read KLASSE DB_SG MULTI <<< $(aws rds describe-db-instances --db-instance-identifier $ALT \
  --query 'DBInstances[0].[DBInstanceClass,VpcSecurityGroups[0].VpcSecurityGroupId,MultiAZ]' --output text)
echo "$KLASSE $DB_SG Multi-AZ: $MULTI"

# 2. Snapshot
aws rds create-db-snapshot --db-instance-identifier $ALT --db-snapshot-identifier $SNAP
aws rds wait db-snapshot-available --db-snapshot-identifier $SNAP

# 3. Snapshot verschlüsselt kopieren
aws rds copy-db-snapshot --source-db-snapshot-identifier $SNAP \
  --target-db-snapshot-identifier $SNAP_KMS --kms-key-id $KMS_KEY
aws rds wait db-snapshot-available --db-snapshot-identifier $SNAP_KMS

# 4. Kopie wiederherstellen. Bei Multi-AZ zusätzlich: --multi-az
aws rds restore-db-instance-from-db-snapshot \
  --db-instance-identifier webshop-db-neu --db-snapshot-identifier $SNAP_KMS \
  --db-instance-class $KLASSE --db-subnet-group-name db-subnets \
  --vpc-security-group-ids $DB_SG --no-publicly-accessible
aws rds wait db-instance-available --db-instance-identifier webshop-db-neu

# 5. Passwort der neuen DB in Secrets Manager verwalten (neues Secret)
aws rds modify-db-instance --db-instance-identifier webshop-db-neu \
  --manage-master-user-password --apply-immediately

# 6. Alte DB umbenennen, warten bis sie unter dem neuen Namen da ist
aws rds modify-db-instance --db-instance-identifier $ALT \
  --new-db-instance-identifier webshop-db-alt --apply-immediately
until aws rds describe-db-instances --db-instance-identifier webshop-db-alt \
  > /dev/null 2>&1; do sleep 15; done
aws rds wait db-instance-available --db-instance-identifier webshop-db-neu

# 7. Neue DB bekommt den alten Namen und damit den alten Endpoint
aws rds modify-db-instance --db-instance-identifier webshop-db-neu \
  --new-db-instance-identifier $ALT --apply-immediately
until aws rds describe-db-instances --db-instance-identifier $ALT \
  > /dev/null 2>&1; do sleep 15; done
aws rds wait db-instance-available --db-instance-identifier $ALT
```

## Prüfen, ob es geht
```bash
aws rds describe-db-instances --db-instance-identifier webshop-db \
  --query 'DBInstances[0].[StorageEncrypted,KmsKeyId,Endpoint.Address]' --output text
# erwartet: True, eine Key-ARN, der gewohnte Endpoint
```
Dann Daten prüfen: [Verbindung von EC2 testen](verbindung-von-ec2-testen.md).

## Typische Fehler
- Neue DB liegt in der Default-VPC → `--db-subnet-group-name` und `--vpc-security-group-ids` vergessen.
- App kommt nach dem Umbenennen nicht drauf → der neue DNS-Name braucht etwa 10 Minuten.
- App meldet falsches Passwort → CLI-Schritt 5 hat ein neues Secret erzeugt, ARN in der App anpassen.
- Eigene Parameter fehlen → `--db-parameter-group-name` beim Restore angeben.

## Aufräumen
Erst wenn die neue DB geprüft ist:
```bash
aws rds modify-db-instance --db-instance-identifier webshop-db-alt \
  --no-deletion-protection --apply-immediately
aws rds delete-db-instance --db-instance-identifier webshop-db-alt \
  --skip-final-snapshot --delete-automated-backups
aws rds delete-db-snapshot --db-snapshot-identifier $SNAP
aws rds delete-db-snapshot --db-snapshot-identifier $SNAP_KMS
```

## Mehr dazu
- [AWS: RDS verschlüsseln](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.Encryption.html)
- [AWS: DB umbenennen](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_RenameInstance.html)
- [Eigener KMS-Key](../kms/eigenen-key-mit-alias-und-rotation.md)
