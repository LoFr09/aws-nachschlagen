[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Manuellen Snapshot erstellen und daraus wiederherstellen

**Dienst:** RDS · **Stichwörter:** rds, snapshot, db snapshot, backup, sicherung, restore, wiederherstellen, restore from snapshot, neue instanz, create-db-snapshot, restore-db-instance-from-db-snapshot

## Ziel
Ein Snapshot ist ein Foto der Datenbank. Daraus machst du eine **neue** Datenbank. Die alte bleibt, wie sie ist.

## Voraussetzungen
[Datenbank](datenbank-multi-az-mit-secrets-manager.md) mit Status **Available**, dazu [`db-subnets` und `db-sg`](db-subnet-group-und-security-group.md).

## Schritte in der Konsole
1. RDS → **Snapshots** → **Take snapshot**.
2. `webshop-db` wählen, Name `webshop-db-snap-1` → **Take snapshot**.
3. Warten auf **Available**.
4. Snapshot wählen → **Actions** → **Restore snapshot**.
5. Neuer Name `webshop-db-restore`.
6. Deine VPC, `db-subnets`, **Public access** **No**, `db-sg` wählen, `default` entfernen.
7. Klasse und Multi-AZ wie vorher → **Restore DB instance**.
8. Wenn **Available**: **Modify** → **Manage master credentials in AWS Secrets Manager** → **Continue** → **Apply immediately** → **Modify DB instance**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Stand von 10:15 Uhr | [Point-in-Time-Restore](automatische-backups-und-point-in-time-restore.md) |
| in eine andere Region | **Actions** → **Copy snapshot** → **Destination Region** |
| in ein anderes Konto | **Actions** → **Share snapshot** |
| verschlüsselt | in Schritt 6 **Enable encryption** |

## Prüfen
1. Neue Datenbank ist **Available**, mit `db-subnets` und nur `db-sg`.
2. Mit dem **neuen** Endpoint [verbinden](verbindung-von-ec2-testen.md) und eine alte Tabelle abfragen.

## Typische Fehler
- Name schon vergeben → einen neuen nehmen. In die alte Datenbank zurück geht nicht.
- App sieht die Daten nicht → sie nutzt noch den alten Endpoint.
- Eigene Einstellungen fehlen → eigene Parameter Group anhängen.
- Speicher kleiner machen geht nicht → gleich gross oder grösser.

## Aufräumen
Zuerst `webshop-db-restore` löschen, dann den Snapshot. Ein Snapshot von Hand läuft nie ab und kostet weiter.

## Mehr dazu
[RDS einfach erklärt](einfach-erklaert.md) · [Policy: Snapshot](../../Policy/rds/rds-snapshot.md) · [AWS: Aus Snapshot wiederherstellen](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_RestoreFromSnapshot.html)
