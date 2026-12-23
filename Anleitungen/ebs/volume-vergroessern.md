[Startseite](../../README.md) · [EBS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# EBS-Volume vergrössern und Dateisystem erweitern

**Dienst:** EBS · **Stichwörter:** ebs, volume vergrössern, resize, modify-volume, elastic volumes, growpart, xfs_growfs, resize2fs, partition, optimizing, speicher voll, root volume

## Ziel
Ein Volume im laufenden Betrieb grösser machen und danach Partition und Dateisystem auf der Instanz auf die neue Grösse erweitern.

## Voraussetzungen
- Volume angehängt und gemountet: [volume-anlegen-anhaengen-mounten.md](volume-anlegen-anhaengen-mounten.md)
- Zur Sicherheit vorher ein Snapshot: [snapshot-erstellen-und-wiederherstellen.md](snapshot-erstellen-und-wiederherstellen.md)

## Schritte in der Konsole
1. EC2 → Elastic Block Store → **Volumes** → Volume wählen → **Actions** → **Modify volume**.
2. **Size:** neue Grösse eintragen, z. B. `20` → **Modify** → bestätigen.
3. Warten, bis der Zustand der Änderung `optimizing` oder `completed` ist. Ab `optimizing` kannst du das Dateisystem schon erweitern.
4. Auf der Instanz Partition (falls vorhanden) und Dateisystem erweitern, siehe unten. Ohne diesen Schritt zeigt `df` weiter die alte Grösse.

Verkleinern geht nicht. Dafür brauchst du ein neues, kleineres Volume und kopierst die Daten.

## Schritte mit der CLI
Von deinem Rechner:
```bash
aws ec2 modify-volume --volume-id "$VOL_ID" --size 20

# Fortschritt: warten bis optimizing oder completed
aws ec2 describe-volumes-modifications --volume-ids "$VOL_ID" \
  --query 'VolumesModifications[0].[ModificationState,Progress,TargetSize]' --output text
```

Auf der Instanz, Fall A: **Zusatz-Volume ohne Partition** (z. B. `nvme1n1` auf `/data`):
```bash
lsblk                       # nvme1n1 zeigt 20G, keine Partition darunter
sudo xfs_growfs -d /data    # XFS: Mountpunkt angeben
df -hT /data
```

Fall B: **Root-Volume mit Partition** (`nvme0n1` mit `nvme0n1p1` auf `/`):
```bash
lsblk                         # nvme0n1 20G, nvme0n1p1 noch 8G
sudo growpart /dev/nvme0n1 1  # Leerzeichen zwischen Gerät und Partitionsnummer
lsblk                         # nvme0n1p1 jetzt so gross wie das Volume
sudo xfs_growfs -d /          # Dateisystem auf / erweitern
df -hT /
```
Ist das Dateisystem `ext4` statt `xfs` (siehe `df -hT`), nimmst du `sudo resize2fs /dev/nvme0n1p1` statt `xfs_growfs`.

## Prüfen, ob es geht
```bash
df -hT /data
```
Erwartet: Grösse rund 20G. Von aussen:
```bash
aws ec2 describe-volumes --volume-ids "$VOL_ID" --query 'Volumes[0].Size' --output text
```
Erwartet: `20`.

## Typische Fehler
- `df` zeigt alte Grösse → nur das Volume geändert, Dateisystem nicht erweitert → `xfs_growfs` bzw. `growpart` und `xfs_growfs`.
- `NOCHANGE: partition 1 ... cannot be grown` → Partition ist schon so gross wie das Volume → prüfen, ob `modify-volume` durch ist.
- `must supply partition-number` → Leerzeichen vergessen (`/dev/nvme0n1 1`, nicht `/dev/nvme0n11`).
- `xfs_growfs: ... is not a mounted XFS filesystem` → falscher Mountpunkt oder kein XFS → `df -hT` prüfen.
- `data size unchanged, skipping` → Partition noch nicht erweitert (Fall B) oder Änderung noch nicht angekommen.
- Zweite Änderung kurz nach der ersten wird abgelehnt → AWS erlaubt eine neue Änderung am selben Volume erst nach einer Wartezeit → gleich beim ersten Mal die Zielgrösse wählen.

## Aufräumen
Nichts Zusätzliches. Volume und Sicherungs-Snapshot wie in [volume-anlegen-anhaengen-mounten.md](volume-anlegen-anhaengen-mounten.md) und [snapshot-erstellen-und-wiederherstellen.md](snapshot-erstellen-und-wiederherstellen.md) löschen.

## Passende Policys
- [../../Policy/ec2/ec2-ebs-snapshot.md](../../Policy/ec2/ec2-ebs-snapshot.md)
