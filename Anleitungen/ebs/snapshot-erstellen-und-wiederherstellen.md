[Startseite](../../README.md) · [EBS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# EBS-Snapshot erstellen und daraus ein Volume wiederherstellen

**Dienst:** EBS · **Stichwörter:** ebs, snapshot, backup, sicherung, create-snapshot, wiederherstellen, restore, volume aus snapshot, andere az, delete-snapshot

## Ziel
Ein Snapshot ist eine Sicherung einer Festplatte (Volume). Daraus machst du ein neues Volume, auch in einem anderen Rechenzentrum (Availability Zone).

## Voraussetzungen
Ein [Volume mit Daten](volume-anlegen-anhaengen-mounten.md).

## Schritte in der Konsole
**Sichern:**
1. EC2 → Elastic Block Store → **Volumes** → Volume markieren → **Actions** → **Create snapshot**.
2. Tag `Name` = `web-daten-snap` → **Create snapshot**.
3. **Snapshots**: warten, bis `Completed` steht.

**Wiederherstellen:**
1. Snapshot markieren → **Actions** → **Create volume from snapshot**.
2. **Availability Zone** der Ziel-Instanz (Server) wählen → **Create volume**.
3. Volume markieren → **Actions** → **Attach volume** → Instanz wählen → **Attach volume**.
4. Auf der Instanz mounten (einhängen). **Nie formatieren**, sonst sind die Daten weg:
```bash
lsblk
sudo mkdir -p /data-kopie
sudo mount /dev/nvme1n1 /data-kopie   # Name aus lsblk
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| in anderer Region | Snapshot → **Actions** → **Copy snapshot** |
| Kopie verschlüsselt | beim Kopieren Verschlüsselung einschalten |
| ganzer Server | [AMI erstellen](../ec2/ami-aus-instanz-erstellen.md) |

## Prüfen
`ls /data-kopie` zeigt dieselben Dateien wie das Original.

## Typische Fehler
- Volume lässt sich nicht anhängen → Zone der Instanz und des Volumes müssen gleich sein.
- Fehler mit `UUID` beim Mounten → Original hängt am selben Server. `sudo mount -o nouuid /dev/nvme2n1 /data-kopie` nehmen.
- Snapshot nicht in der Liste → Filter «Owned by me».

## Aufräumen
Beides kostet, bis es gelöscht ist.
1. `sudo umount /data-kopie`, dann Volume **Detach volume** und **Delete volume**.
2. Snapshot → **Actions** → **Delete snapshot**.

## Mehr dazu
[EC2 einfach erklärt](../ec2/einfach-erklaert.md) · [Policy: Snapshots](../../Policy/ec2/ec2-ebs-snapshot.md) · [AWS: Snapshot erstellen](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-create-snapshot.html)
