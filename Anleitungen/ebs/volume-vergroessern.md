[Startseite](../../README.md) · [EBS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# EBS-Volume vergrössern und Dateisystem erweitern

**Dienst:** EBS · **Stichwörter:** ebs, volume vergrössern, resize, modify-volume, elastic volumes, growpart, xfs_growfs, resize2fs, partition, optimizing, speicher voll, root volume

## Ziel
Eine Festplatte (Volume) grösser machen, während der Server läuft. Das sind zwei Teile: zuerst in AWS, dann auf dem Server.

## Voraussetzungen
Zur Sicherheit vorher ein [Snapshot](snapshot-erstellen-und-wiederherstellen.md) (Sicherung).

## Schritte in der Konsole
1. EC2 → Elastic Block Store → **Volumes** → Volume markieren → **Actions** → **Modify volume**.
2. **Size:** `20` → **Modify** → bestätigen.
3. Warten, bis `optimizing` oder `completed` steht.
4. Instanz (Server) → **Connect** → **Session Manager** → **Connect**. Aufbau ansehen:
```bash
lsblk
df -hT
```
5. **Zusätzliche Platte** ohne Partition (Unterteilung), hier auf `/data`:
```bash
sudo xfs_growfs -d /data
```
6. **Hauptplatte** mit Partition `nvme0n1p1`, auf `/`:
```bash
sudo growpart /dev/nvme0n1 1   # Leerzeichen vor der 1
sudo xfs_growfs -d /
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| `df -hT` zeigt `ext4` | `sudo resize2fs /dev/nvme0n1p1` statt `xfs_growfs` |
| schnellere Platte | bei Schritt 2 **Volume type**, **IOPS** oder **Throughput** ändern, Rest weglassen |
| kleiner machen | geht nicht. Neues Volume anlegen und Daten kopieren. |

## Prüfen
`df -hT` zeigt rund 20G.

## Typische Fehler
- `df` zeigt die alte Grösse → Schritt 5 oder 6 fehlt.
- `NOCHANGE` bei `growpart` → Schritt 3 abwarten, oder die Partition ist schon gross genug.
- `is not a mounted XFS filesystem` → Falscher Ordner oder kein XFS, `df -hT` lesen.
- Zweite Änderung abgelehnt → Warten, bis die erste `completed` ist. Erlaubt sind 4 in 24 Stunden.

## Aufräumen
Das grössere Volume kostet mehr und lässt sich nicht verkleinern. Den Snapshot löschen, wenn alles geht.

## Mehr dazu
[EC2 einfach erklärt](../ec2/einfach-erklaert.md) · [Policy: EBS](../../Policy/ec2/ec2-ebs-snapshot.md) · [AWS: Dateisystem vergrössern](https://docs.aws.amazon.com/ebs/latest/userguide/recognize-expanded-volume-linux.html)
