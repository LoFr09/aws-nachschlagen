[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Automatische Backups und Point-in-Time-Restore

**Dienst:** RDS · **Stichwörter:** rds, automated backups, automatische sicherung, backup retention period, aufbewahrung, pitr, point-in-time, zeitpunkt wiederherstellen, LatestRestorableTime, restore-db-instance-to-point-in-time

## Ziel
AWS sichert die Datenbank jeden Tag. Du kannst auf eine bestimmte Uhrzeit zurück. Dabei entsteht immer eine **neue** Datenbank.

## Voraussetzungen
[Datenbank](datenbank-multi-az-mit-secrets-manager.md) mit Status **Available**, dazu [`db-subnets` und `db-sg`](db-subnet-group-und-security-group.md).

## Schritte in der Konsole
**Backups einschalten**
1. RDS → **Databases** → `webshop-db` → **Modify**.
2. **Backup retention period** `7` → **Continue** → **Apply immediately** → **Modify DB instance**.

**Zurückholen**
1. **Automated backups** → `webshop-db` wählen → **Actions** → **Restore to point in time**.
2. **Latest restorable time** oder **Custom** mit Datum und Zeit (deine lokale Zeit).
3. **DB instance identifier** `webshop-db-pitr`.
4. `db-subnets`, **Public access** **No**, `db-sg` → **Restore to point in time**.
5. Wenn **Available**: **Modify** → **Manage master credentials in AWS Secrets Manager** → **Continue** → **Apply immediately** → **Modify DB instance**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| 30 Tage aufbewahren | `30` (höchstens 35) |
| länger als 35 Tage | [Snapshot von Hand](snapshot-und-restore.md) |
| Backup nachts um 2 | **Modify** → **Backup window** (Zeit in UTC) |
| keine Backups | `0` |

## Prüfen
1. `webshop-db`: Retention steht auf 7 Tagen.
2. `webshop-db-pitr` ist **Available**. Mit dem neuen Endpoint [Daten ansehen](verbindung-von-ec2-testen.md).

## Typische Fehler
- Zeitpunkt abgelehnt → zu neu. Die letzten etwa 5 Minuten fehlen.
- Kein Restore möglich → Retention stand auf 0.
- App zeigt alte Daten → Endpoint in der App ändern.
- Eigene Einstellungen fehlen → eigene Parameter Group anhängen.

## Aufräumen
`webshop-db-pitr` löschen, Snapshot und Backups abwählen. Beide Datenbanken kosten, solange sie laufen.

## Mehr dazu
[RDS einfach erklärt](einfach-erklaert.md) · [AWS: Point-in-Time-Restore](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html) · [AWS: Aufbewahrung](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.BackupRetention.html)
