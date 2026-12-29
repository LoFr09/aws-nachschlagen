[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Tabelle von Hand sichern und wiederherstellen

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, backup, on-demand backup, sicherung, restore, wiederherstellen, create-backup, restore-table-from-backup, TableAlreadyExistsException, BackupInUseException

## Ziel
Du sicherst die Tabelle einmal von Hand, z. B. vor einem Update. Aus dem Backup machst du eine neue Tabelle.

## Voraussetzungen
[Tabelle `Bestellungen`](tabelle-mit-partition-sort-key-und-gsi.md) mit Einträgen.

## Schritte in der Konsole
**Sichern**
1. DynamoDB → **Tables** → `Bestellungen` → Reiter **Backups**.
2. **Create backup**. Kommt eine Auswahl: die On-demand-Variante.
3. Name `bestellungen-vor-update` → **Create backup**. Warten auf **Available**.

**Zurückholen**
1. Links **Backups** → Backup wählen → **Restore**.
2. Neuer Name `BestellungenRestore`, ganze Tabelle mit Indizes → **Restore**. Dauert einige Minuten.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| auf eine Uhrzeit zurück | [PITR](point-in-time-recovery.md) |
| jeden Tag automatisch | AWS Backup mit einem Backup-Plan |
| in eine andere Region | beim Restore die Region wählen |
| Daten als Datei | [Export nach S3](export-nach-s3.md) |

## Prüfen
`BestellungenRestore` ist **Active**, hat `status-index` und dieselben Einträge.

## Typische Fehler
- `TableAlreadyExistsException` → neuen Namen nehmen. In die alte Tabelle geht es nicht.
- App sieht die Daten nicht → Tabellennamen in der App ändern.
- TTL, Streams, PITR, Tags, Auto Scaling und Alarme fehlen → neu einschalten.

## Aufräumen
Neue Tabelle löschen, dann das Backup. Es bleibt sonst für immer und kostet nach Grösse.

## Mehr dazu
[DynamoDB einfach erklärt](einfach-erklaert.md) · [Policy: Backup](../../Policy/dynamodb/dynamodb-backup.md) · [AWS: Backup](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Backup.Tutorial.html) · [AWS: Restore](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Restore.Tutorial.html)
