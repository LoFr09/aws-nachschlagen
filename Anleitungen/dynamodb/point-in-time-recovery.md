[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Point-in-time Recovery einschalten und Tabelle wiederherstellen

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, pitr, point-in-time recovery, continuous backups, backup, restore, wiederherstellen, update-continuous-backups, restore-table-to-point-in-time, recovery period, latest restorable time, neue tabelle

## Ziel
PITR ist wie «Rückgängig» für die Tabelle. Du holst den Stand von einer bestimmten Uhrzeit zurück, immer in eine **neue** Tabelle.

## Voraussetzungen
[Tabelle `Bestellungen`](tabelle-mit-partition-sort-key-und-gsi.md)

## Schritte in der Konsole
**Einschalten**
1. DynamoDB → **Tables** → `Bestellungen` → Reiter **Backups**.
2. **Point-in-time recovery (PITR)** → **Edit**.
3. **Turn on point-in-time recovery**, Recovery period `35` Tage → **Save changes**.

**Zurückholen**
1. Am selben Ort → **Restore**.
2. Neuer Name `Bestellungen-restore`, Datum und Zeit wählen → **Restore**.
3. Warten, bis **Restoring** zu **Active** wird.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| 7 Tage | Recovery period `7` (1 bis 35 geht) |
| in eine andere Region | beim Restore die Region wählen |
| länger als 35 Tage | [Backup von Hand](backup-on-demand-und-restore.md) |

## Prüfen
1. Reiter **Backups**: PITR ist **On**.
2. `Bestellungen-restore` → **Explore table items**: Die Einträge sind da.

## Typische Fehler
- Zeitpunkt zu neu → etwa 5 Minuten vor jetzt nehmen.
- Zeitpunkt zu alt → vor dem Einschalten gibt es nichts.
- App zeigt alte Daten → Tabellennamen in der App ändern.
- TTL, Streams, Tags, PITR, Auto Scaling und Alarme fehlen → auf der neuen Tabelle selbst einschalten.

## Aufräumen
`Bestellungen-restore` löschen. PITR ausschalten, es kostet laufend nach Grösse.

## Mehr dazu
[DynamoDB einfach erklärt](einfach-erklaert.md) · [Policy: Backup](../../Policy/dynamodb/dynamodb-backup.md) · [AWS: Wiederherstellen](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/PointInTimeRecovery.Tutorial.html)
