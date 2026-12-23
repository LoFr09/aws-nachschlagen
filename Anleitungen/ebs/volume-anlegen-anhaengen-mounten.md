[Startseite](../../README.md) · [EBS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# EBS-Volume anlegen, anhängen, formatieren und mounten

**Dienst:** EBS · **Stichwörter:** ebs, volume, datenträger, attach-volume, mkfs, xfs, mount, fstab, uuid, nofail, lsblk, nvme, /data, gleiche az

## Ziel
Ein zusätzliches Volume an eine Instanz hängen, mit XFS formatieren, unter `/data` mounten und so in `/etc/fstab` eintragen, dass es nach einem Neustart wieder da ist.

## Voraussetzungen
- Laufende Instanz mit Session Manager: [../ssm/session-manager-statt-ssh.md](../ssm/session-manager-statt-ssh.md)
- Die Availability Zone der Instanz. **Volume und Instanz müssen in derselben AZ liegen.**

## Schritte in der Konsole
1. AZ der Instanz ablesen: EC2 → Instances → Instanz → Tab **Networking** → Availability zone.
2. EC2 → Elastic Block Store → **Volumes** → **Create volume**.
3. **Volume type:** `gp3`, **Size:** `10` GiB, **Availability Zone:** dieselbe wie die Instanz. Verschlüsselung einschalten, wenn verlangt. Tag `Name` = `web-daten`.
4. **Create volume**, warten bis `Available`.
5. Volume markieren → **Actions** → **Attach volume** → Instanz wählen, **Device name** z. B. `/dev/sdf` → **Attach volume**.
6. Weiter auf der Instanz (Session Manager), siehe Befehle unten.

## Schritte mit der CLI
Von deinem Rechner:
```bash
# AZ der Instanz holen
AZ=$(aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].Placement.AvailabilityZone' --output text)

VOL_ID=$(aws ec2 create-volume --availability-zone "$AZ" --size 10 --volume-type gp3 \
  --encrypted \
  --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=web-daten}]' \
  --query VolumeId --output text)
aws ec2 wait volume-available --volume-ids "$VOL_ID"

aws ec2 attach-volume --volume-id "$VOL_ID" --instance-id "$INSTANCE_ID" --device /dev/sdf
aws ec2 wait volume-in-use --volume-ids "$VOL_ID"
```

Auf der Instanz (Session Manager):
```bash
# 1. Gerät finden. Auf Nitro-Instanzen (z. B. t3) heisst /dev/sdf meist /dev/nvme1n1.
lsblk

# 2. Prüfen, ob schon ein Dateisystem drauf ist. "data" = leer.
#    ACHTUNG: mkfs auf einem Volume mit Daten (z. B. aus Snapshot) löscht alles.
sudo file -s /dev/nvme1n1

# 3. Formatieren (nur wenn leer)
sudo mkfs -t xfs /dev/nvme1n1

# 4. Mountpunkt anlegen und mounten
sudo mkdir -p /data
sudo mount /dev/nvme1n1 /data

# 5. Dauerhaft eintragen, per UUID und mit nofail
sudo cp /etc/fstab /etc/fstab.orig
UUID=$(sudo blkid -s UUID -o value /dev/nvme1n1)
echo "UUID=$UUID  /data  xfs  defaults,nofail  0  2" | sudo tee -a /etc/fstab

# 6. fstab testen: aushängen und alles aus fstab neu mounten
sudo umount /data
sudo mount -a
df -hT /data
```
Warum `sudo tee -a` statt `sudo echo ... >> /etc/fstab`: Die Umleitung `>>` macht deine eigene Shell, nicht `sudo`. Ohne Root-Rechte gibt das `Permission denied`.

## Prüfen, ob es geht
```bash
df -hT /data
```
Erwartet: Typ `xfs`, Grösse rund 10G, eingehängt auf `/data`. Nach `sudo reboot` ist `/data` wieder da.

Von aussen:
```bash
aws ec2 describe-volumes --volume-ids "$VOL_ID" \
  --query 'Volumes[0].[State,Attachments[0].InstanceId,Attachments[0].State]' --output text
```
Erwartet: `in-use  i-...  attached`.

## Typische Fehler
- Instanz nicht in der Auswahl beim Attach → Volume in einer anderen AZ → Volume in der AZ der Instanz neu anlegen (oder Snapshot machen und daraus in der richtigen AZ ein Volume erstellen).
- `/dev/sdf` gibt es nicht → Nitro-Instanz, das Gerät heisst `nvme1n1` → `lsblk` benutzen.
- `mount: wrong fs type` → nicht formatiert → `file -s` prüfen, dann `mkfs`.
- Instanz bootet nicht mehr nach Volume-Entfernung → fstab-Eintrag ohne `nofail` oder mit Gerätenamen statt UUID → immer UUID und `nofail`.
- `Permission denied` beim Eintragen in fstab → `sudo echo ... >>` benutzt → `sudo tee -a`.
- Fehler bei `mount -a` → Eintrag falsch → Instanz nicht neu starten, mit `sudo cp /etc/fstab.orig /etc/fstab` zurück.

## Aufräumen
Reihenfolge: auf der Instanz aushängen und fstab-Zeile entfernen, dann abhängen, dann löschen.
```bash
# Auf der Instanz
sudo umount /data
sudo cp /etc/fstab.orig /etc/fstab

# Von deinem Rechner
aws ec2 detach-volume --volume-id "$VOL_ID"
aws ec2 wait volume-available --volume-ids "$VOL_ID"
aws ec2 delete-volume --volume-id "$VOL_ID"
```
Zusätzliche Volumes werden beim Beenden der Instanz nicht automatisch gelöscht, wenn du sie selbst angehängt hast. Am Ende `aws ec2 describe-volumes --filters Name=status,Values=available` prüfen.

## Passende Policys
- [../../Policy/ec2/ec2-ebs-snapshot.md](../../Policy/ec2/ec2-ebs-snapshot.md)
- [../../Policy/ec2/ec2-ssm-session-manager.md](../../Policy/ec2/ec2-ssm-session-manager.md)
