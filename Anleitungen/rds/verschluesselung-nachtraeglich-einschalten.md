[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Unverschlüsselte Datenbank nachträglich verschlüsseln

**Dienst:** RDS · **Stichwörter:** rds, verschlüsselung, encryption at rest, storage encrypted, kms, unverschlüsselt, nachträglich, snapshot, kms key wechseln, restore-db-instance-from-db-snapshot, aws/rds

## Ziel
Verschlüsselung lässt sich bei einer bestehenden Datenbank nicht einschalten. Darum machst du aus einem Snapshot (Foto der Datenbank) eine neue, verschlüsselte.

## Voraussetzungen
- Datenbank `webshop-db`, dazu [`db-subnets` und `db-sg`](db-subnet-group-und-security-group.md).
- **App stoppen.** Was nach dem Snapshot geschrieben wird, fehlt in der neuen Datenbank.

## Schritte in der Konsole
1. RDS → `webshop-db` → **Actions** → **Take snapshot**, Name `webshop-db-unverschluesselt`.
2. **Snapshots** → warten auf **Available** → Snapshot wählen → **Actions** → **Restore snapshot**.
3. Name `webshop-db-neu`, `db-subnets`, **Public access** **No**, `db-sg`. Klasse und Multi-AZ wie vorher.
4. **Enable encryption** → KMS-Key (Schlüssel) wählen → **Restore DB instance**.
5. Wenn **Available**: **Modify** → **Manage master credentials in AWS Secrets Manager** → **Continue** → **Apply immediately** → **Modify DB instance**.
6. Alte Datenbank: **Modify** → **DB instance identifier** `webshop-db-alt`, wieder mit **Apply immediately**. Warten.
7. Neue Datenbank: genauso in `webshop-db` umbenennen. So bleibt der Endpoint gleich.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| eigener Key | vorher [Key anlegen](../kms/eigenen-key-mit-alias-und-rotation.md), in Schritt 4 wählen |
| fast kein Ausfall | verschlüsselte [Read Replica](aufgaben/lesezugriffe-auf-read-replica.md) anlegen, dann **Promote** |

## Prüfen
`webshop-db` → **Configuration**: Encryption **Enabled** und dein Key. Dann [Daten ansehen](verbindung-von-ec2-testen.md).

## Typische Fehler
- App findet die Datenbank nicht → der neue Name braucht etwa 10 Minuten.
- Passwort falsch → es gibt ein neues Secret, in der App eintragen.
- Eigene Einstellungen fehlen → eigene Parameter Group anhängen.

## Aufräumen
Erst nach der Prüfung: `webshop-db-alt` löschen, dann den Snapshot. Bis dahin zahlst du zwei Datenbanken.

## Mehr dazu
[RDS einfach erklärt](einfach-erklaert.md) · [AWS: RDS verschlüsseln](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.Encryption.html) · [AWS: Umbenennen](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_RenameInstance.html)
