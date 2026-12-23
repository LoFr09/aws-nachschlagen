[Startseite](../../README.md) · [EBS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# EBS-Snapshot erstellen und daraus ein Volume wiederherstellen

**Dienst:** EBS · **Stichwörter:** ebs, snapshot, backup, sicherung, create-snapshot, wiederherstellen, restore, volume aus snapshot, andere az, delete-snapshot

## Ziel
Von einem Volume einen Snapshot machen und daraus ein neues Volume erstellen, auch in einer anderen Availability Zone.

## Voraussetzungen
- Ein Volume mit Daten: [volume-anlegen-anhaengen-mounten.md](volume-anlegen-anhaengen-mounten.md)

## Schritte in der Konsole
1. EC2 → Elastic Block Store → **Volumes** → Volume wählen → **Actions** → **Create snapshot**.
2. **Description:** `web-daten Sicherung`, Tag `Name` = `web-daten-snap` → **Create snapshot**.
3. EC2 → Elastic Block Store → **Snapshots**: warten, bis Status `Completed`.
4. Wiederherstellen: Snapshot wählen → **Actions** → **Create volume from snapshot** → gewünschte **Availability Zone** wählen → **Create volume**.
5. Das neue Volume an eine Instanz in derselben AZ hängen und mounten, **ohne** zu formatieren.

## Schritte mit der CLI
```bash
SNAP_ID=$(aws ec2 create-snapshot --volume-id "$VOL_ID" \
  --description "web-daten Sicherung" \
  --tag-specifications 'ResourceType=snapshot,Tags=[{Key=Name,Value=web-daten-snap}]' \
  --query SnapshotId --output text)
aws ec2 wait snapshot-completed --snapshot-ids "$SNAP_ID"

# Neues Volume aus dem Snapshot, z. B. in der AZ einer anderen Instanz
NEU_VOL=$(aws ec2 create-volume --snapshot-id "$SNAP_ID" \
  --availability-zone eu-central-1b --volume-type gp3 \
  --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=web-daten-kopie}]' \
  --query VolumeId --output text)
aws ec2 wait volume-available --volume-ids "$NEU_VOL"

aws ec2 attach-volume --volume-id "$NEU_VOL" --instance-id "$ANDERE_INSTANZ" --device /dev/sdg
```
Auf der Instanz:
```bash
lsblk
sudo file -s /dev/nvme2n1     # zeigt XFS: NICHT formatieren
sudo mkdir -p /data-kopie
sudo mount /dev/nvme2n1 /data-kopie
ls /data-kopie
```
Hängen Original und Kopie an **derselben** Instanz, haben beide dieselbe XFS-UUID. Dann scheitert `mount` mit einem UUID-Fehler. Für einen kurzen Test geht `sudo mount -o nouuid /dev/nvme2n1 /data-kopie`.

## Prüfen, ob es geht
```bash
aws ec2 describe-snapshots --snapshot-ids "$SNAP_ID" \
  --query 'Snapshots[0].[State,VolumeId,VolumeSize]' --output text
```
Erwartet: `completed  vol-...  10`. Auf der Instanz zeigt `ls /data-kopie` dieselben Dateien wie das Original.

## Typische Fehler
- Daten weg nach dem Wiederherstellen → neues Volume mit `mkfs` formatiert → bei Volumes aus Snapshots nie `mkfs`, vorher `file -s` prüfen.
- Volume lässt sich nicht an die Instanz hängen → falsche AZ → beim `create-volume` die AZ der Ziel-Instanz angeben.
- Snapshot nicht in der Liste → Konsole zeigt nicht nur eigene Snapshots → Filter «Owned by me», in der CLI `--owner-ids self`.
- Mount scheitert mit UUID-Fehler → Original und Kopie an derselben Instanz → `-o nouuid` oder an eine andere Instanz hängen.

## Aufräumen
Reihenfolge: Kopie aushängen, abhängen, Volume löschen, dann Snapshot löschen.
```bash
aws ec2 detach-volume --volume-id "$NEU_VOL"
aws ec2 wait volume-available --volume-ids "$NEU_VOL"
aws ec2 delete-volume --volume-id "$NEU_VOL"
aws ec2 delete-snapshot --snapshot-id "$SNAP_ID"
```
Am Ende prüfen: `aws ec2 describe-snapshots --owner-ids self`. Snapshots kosten auch, wenn das Volume schon weg ist.

## Passende Policys
- [../../Policy/ec2/ec2-ebs-snapshot.md](../../Policy/ec2/ec2-ebs-snapshot.md)
