[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Point-in-time Recovery einschalten und Tabelle wiederherstellen

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, pitr, point-in-time recovery, continuous backups, backup, restore, wiederherstellen, update-continuous-backups, restore-table-to-point-in-time, recovery period, latest restorable time, neue tabelle

## Ziel
PITR auf `Bestellungen` einschalten und bei Bedarf den Stand von vor einigen Minuten in eine neue Tabelle `Bestellungen-restore` zurückholen.

## Voraussetzungen
Tabelle `Bestellungen`, siehe [tabelle-mit-partition-sort-key-und-gsi.md](tabelle-mit-partition-sort-key-und-gsi.md).

## Schritte in der Konsole
1. DynamoDB → Tables → `Bestellungen` → Tab Backups.
2. Im Abschnitt Point-in-time recovery (PITR) → Edit.
3. Turn on point-in-time recovery, Recovery period 1 bis 35 Tage → Save changes.
4. Wiederherstellen: im selben Abschnitt → Restore. Neuer Tabellenname `Bestellungen-restore`, Datum und Zeit wählen → Restore. Die neue Tabelle steht auf Restoring, danach Active.

## Schritte mit der CLI
```bash
TABLE=Bestellungen

# 1. PITR einschalten, Zeitraum 1 bis 35 Tage (35 = Maximum)
aws dynamodb update-continuous-backups --table-name $TABLE \
  --point-in-time-recovery-specification PointInTimeRecoveryEnabled=true,RecoveryPeriodInDays=35

# 2. Wiederherstellen: immer in eine NEUE Tabelle
aws dynamodb restore-table-to-point-in-time \
  --source-table-name $TABLE \
  --target-table-name ${TABLE}-restore \
  --use-latest-restorable-time
# oder bestimmter Zeitpunkt (muss im Fenster Earliest..Latest liegen):
#   --restore-date-time 2026-12-04T10:15:00Z

aws dynamodb wait table-exists --table-name ${TABLE}-restore
```

## Prüfen, ob es geht
```bash
aws dynamodb describe-continuous-backups --table-name Bestellungen \
  --query 'ContinuousBackupsDescription.PointInTimeRecoveryDescription'
# erwartet: "PointInTimeRecoveryStatus": "ENABLED", "RecoveryPeriodInDays": 35,
#           EarliestRestorableDateTime und LatestRestorableDateTime gesetzt

aws dynamodb scan --table-name Bestellungen-restore --select COUNT
```

## Typische Fehler
- Restore scheitert, Zeitpunkt zu neu → `LatestRestorableDateTime` liegt laut Doku etwa 5 Minuten vor jetzt → `--use-latest-restorable-time` nehmen oder Zeitpunkt aus `describe-continuous-backups` ablesen.
- Restore scheitert, Zeitpunkt zu alt → vor `EarliestRestorableDateTime` (also vor dem Einschalten von PITR) → ein späterer Zeitpunkt.
- Restore in die bestehende Tabelle geht nicht → laut Doku legt ein Restore immer eine neue Tabelle an → neuer Name, danach die App umstellen.
- Auf der neuen Tabelle fehlen Tags, TTL, Streams, PITR, Auto Scaling, Alarme oder IAM-Policys → laut Doku übernimmt ein Restore nur Daten, GSIs/LSIs, Kapazität und Verschlüsselung → den Rest auf der neuen Tabelle selbst setzen.
- `PointInTimeRecoveryStatus` ist DISABLED, obwohl `ContinuousBackupsStatus` ENABLED zeigt → das zweite ist laut Doku immer ENABLED und sagt nichts über PITR → nur `PointInTimeRecoveryStatus` zählt.
- RecoveryPeriodInDays abgelehnt → Wert ausserhalb 1 bis 35.

## Aufräumen
```bash
aws dynamodb delete-table --table-name Bestellungen-restore
aws dynamodb update-continuous-backups --table-name Bestellungen \
  --point-in-time-recovery-specification PointInTimeRecoveryEnabled=false
```
Wird eine Tabelle mit eingeschaltetem PITR gelöscht, legt DynamoDB laut Doku ein System-Backup `<tabelle>$DeletedTableBackup` an und bewahrt es 35 Tage ohne Zusatzkosten auf.

## Passende Policys
- [../../Policy/dynamodb/dynamodb-backup.md](../../Policy/dynamodb/dynamodb-backup.md)
- [../../Policy/dynamodb/dynamodb-voll-eine-tabelle.md](../../Policy/dynamodb/dynamodb-voll-eine-tabelle.md)
