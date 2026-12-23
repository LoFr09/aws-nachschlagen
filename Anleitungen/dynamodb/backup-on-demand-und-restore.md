[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Tabelle von Hand sichern und wiederherstellen

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, backup, on-demand backup, sicherung, restore, wiederherstellen, create-backup, restore-table-from-backup, TableAlreadyExistsException, BackupInUseException

## Ziel
Ein Backup von `Bestellungen` erstellen und daraus eine neue Tabelle machen. Das Backup bleibt, bis du es löschst.

## Voraussetzungen
Tabelle `Bestellungen` mit Daten: [tabelle-mit-partition-sort-key-und-gsi.md](tabelle-mit-partition-sort-key-und-gsi.md). Backups kosten nach Grösse.

## Schritte in der Konsole
Backup:
1. DynamoDB → **Tables** → `Bestellungen` → Tab **Backups**.
2. **Create backup**, bei Auswahl die On-demand-Variante.
3. Name `bestellungen-vor-update` → **Create backup**.

Restore:
1. Links **Backups** → Backup wählen → **Restore**.
2. Neuer Name `BestellungenRestore`, ganze Tabelle mit Indizes → **Restore**.

## Schritte mit der CLI
```bash
TABELLE=Bestellungen
NEU=BestellungenRestore

# 1. Backup
BACKUP_ARN=$(aws dynamodb create-backup --table-name $TABELLE \
  --backup-name bestellungen-vor-update \
  --query BackupDetails.BackupArn --output text)

# 2. Status, wiederholen bis AVAILABLE
aws dynamodb describe-backup --backup-arn $BACKUP_ARN \
  --query BackupDescription.BackupDetails.BackupStatus --output text

# 3. Restore in eine neue Tabelle (dauert mehrere Minuten)
aws dynamodb restore-table-from-backup \
  --target-table-name $NEU --backup-arn $BACKUP_ARN
aws dynamodb wait table-exists --table-name $NEU
```

## Prüfen, ob es geht
```bash
aws dynamodb describe-table --table-name $NEU \
  --query 'Table.[TableStatus,GlobalSecondaryIndexes[].IndexName]'
# erwartet: ACTIVE und status-index

aws dynamodb scan --table-name $TABELLE --select COUNT --query Count
aws dynamodb scan --table-name $NEU --select COUNT --query Count
# erwartet: beide Zahlen gleich
```

## Typische Fehler
- `TableAlreadyExistsException` → Restore geht nur in eine neue Tabelle, anderen Namen nehmen.
- App sieht die Daten nicht → sie nutzt noch den alten Tabellennamen.
- TTL, Streams, PITR, Tags, Auto Scaling und Alarme fehlen → werden nicht wiederhergestellt, neu einrichten.
- `wait` bricht mit `Max attempts exceeded` ab → der Restore läuft weiter, `wait` nochmals starten.

## Aufräumen
```bash
aws dynamodb delete-table --table-name $NEU
aws dynamodb delete-backup --backup-arn $BACKUP_ARN
```

## Mehr dazu
- [AWS: Backup erstellen](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Backup.Tutorial.html)
- [AWS: Tabelle wiederherstellen](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Restore.Tutorial.html)
- [Auf einen Zeitpunkt zurück: PITR](point-in-time-recovery.md)
- [Policy: Backup](../../Policy/dynamodb/dynamodb-backup.md)
