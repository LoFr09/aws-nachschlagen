[Startseite](../../README.md) · [EBS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# EBS-Volume anlegen, anhängen, formatieren und mounten

**Dienst:** EBS · **Stichwörter:** ebs, volume, datenträger, attach-volume, mkfs, xfs, mount, fstab, uuid, nofail, lsblk, nvme, /data, gleiche az

## Ziel
Ein Volume ist eine Festplatte für einen Server (Instanz). Du machst sie unter `/data` benutzbar (mounten), auch nach einem Neustart.

## Voraussetzungen
Laufende Instanz mit [Session Manager](../ssm/session-manager-statt-ssh.md).

## Schritte in der Konsole
1. EC2 → Instances → Instanz → Tab **Networking**: **Availability zone** (Rechenzentrum) merken.
2. EC2 → Elastic Block Store → **Volumes** → **Create volume**.
3. **Volume type** `gp3`, **Size** `10` GiB, **dieselbe Availability Zone**, Tag `Name` = `web-daten` → **Create volume**.
4. Warten auf `Available`.
5. Volume markieren → **Actions** → **Attach volume** → Instanz, **Device name** `/dev/sdf` → **Attach volume**.
6. Instanz → **Connect** → **Session Manager** → **Connect**. Namen der Platte suchen:
```bash
lsblk
sudo file -s /dev/nvme1n1   # "data" heisst leer
```
7. **Nur wenn leer**, sonst sind die Daten weg:
```bash
sudo mkfs -t xfs /dev/nvme1n1
```
8. Mounten und dauerhaft eintragen:
```bash
sudo mkdir -p /data
sudo cp /etc/fstab /etc/fstab.orig
ID=$(sudo blkid -s UUID -o value /dev/nvme1n1)
echo "UUID=$ID /data xfs defaults,nofail 0 2" | sudo tee -a /etc/fstab
sudo mount -a
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| verschlüsselt | bei Schritt 3 Verschlüsselung einschalten |
| ext4 | `mkfs -t ext4`, in der `echo`-Zeile `ext4` |
| anderer Ordner | `/data` überall ersetzen |
| Platte hat schon Daten | Schritt 7 weglassen |

## Prüfen
`df -hT /data` zeigt `xfs` und rund 10G, auch nach `sudo reboot`.

## Typische Fehler
- Instanz nicht in der Auswahl → Volume liegt in einer anderen Zone. Neu anlegen.
- `/dev/nvme1n1` fehlt → Namen aus `lsblk` nehmen.
- Fehler bei `mount -a` → **Nicht neu starten.** Zurück mit `sudo cp /etc/fstab.orig /etc/fstab`.

## Aufräumen
1. `sudo umount /data` und `sudo cp /etc/fstab.orig /etc/fstab`.
2. Volume → **Actions** → **Detach volume**, dann **Delete volume**. Es kostet auch ohne Instanz.

## Mehr dazu
[EC2 einfach erklärt](../ec2/einfach-erklaert.md) · [Policy: EBS](../../Policy/ec2/ec2-ebs-snapshot.md) · [AWS: Volume benutzbar machen](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-using-volumes.html)
