[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Eigenes AMI aus einer Instanz erstellen und davon starten

**Dienst:** EC2 · **Stichwörter:** ami, image, golden image, create-image, eigenes abbild, no-reboot, deregister, snapshot, owners self, vorlage, launch template ami

## Ziel
Aus einer fertig eingerichteten Instanz ein eigenes AMI machen. Neue Instanzen daraus starten ohne Installation, weil alles schon im Abbild ist.

## Voraussetzungen
- Eine eingerichtete Instanz, z. B. der Webserver: [webserver-mit-user-data-und-imdsv2.md](webserver-mit-user-data-und-imdsv2.md)

## Schritte in der Konsole
1. EC2 → **Instances** → Instanz wählen → **Actions** → **Image and templates** → **Create image**.
2. **Image name:** `web-ami-v1`, **Image description** optional.
3. Die Einstellung zum Neustart auf dem Standard lassen: AWS startet die Instanz für ein konsistentes Abbild neu. Ohne Neustart kann das Dateisystem im Abbild inkonsistent sein.
4. **Create image**.
5. EC2 → Images → **AMIs**: warten, bis **Status** `Available` ist.
6. Starten: AMI wählen → **Launch instance from AMI**.

## Schritte mit der CLI
```bash
# AMI erstellen (die Instanz wird dafür neu gestartet)
AMI_EIGEN=$(aws ec2 create-image --instance-id "$INSTANCE_ID" \
  --name web-ami-v1 --description "Apache vorinstalliert" \
  --tag-specifications 'ResourceType=image,Tags=[{Key=Name,Value=web-ami-v1}]' \
  --query ImageId --output text)

# Ohne Neustart (schneller, aber Daten auf der Platte evtl. nicht konsistent):
# aws ec2 create-image --instance-id "$INSTANCE_ID" --name web-ami-v1 --no-reboot

aws ec2 wait image-available --image-ids "$AMI_EIGEN"

# Neue Instanz aus dem eigenen AMI
aws ec2 run-instances --image-id "$AMI_EIGEN" --instance-type t3.micro \
  --subnet-id "$PUB_A" --security-group-ids "$WEB_SG" --associate-public-ip-address \
  --iam-instance-profile Name=web-ec2-rolle \
  --metadata-options HttpTokens=required,HttpEndpoint=enabled \
  --query 'Instances[0].InstanceId' --output text
```

Wichtig für den Webserver mit Instance-ID: Die `index.html` im AMI enthält die ID der **alten** Instanz. Damit jede neue Instanz ihre eigene ID zeigt, gibst du beim Start aus dem AMI wieder ein kurzes User-Data-Skript mit, das nur Token holt, ID abfragt und `index.html` neu schreibt (Apache ist ja schon installiert).

## Prüfen, ob es geht
```bash
aws ec2 describe-images --owners self --image-ids "$AMI_EIGEN" \
  --query 'Images[0].[ImageId,Name,State]' --output text
```
Erwartet: `available`. Die neue Instanz liefert die Webseite, ohne dass `dnf install` lief.

## Typische Fehler
- AMI bleibt lange `pending` → normal bei grossen Volumes → mit `wait image-available` warten.
- Neue Instanzen zeigen alle dieselbe alte Instance-ID → `index.html` wurde mit ins AMI kopiert → beim Start User Data mitgeben, das die Seite neu schreibt.
- User Data der Quellinstanz läuft auf der neuen Instanz nicht → User Data gehört zur Instanz, nicht zum AMI → beim Start neu angeben.
- AMI in der Auswahl nicht zu finden → in der Konsole unter AMIs den Filter auf «Owned by me» stellen.

## Aufräumen
Reihenfolge: Instanzen aus dem AMI beenden, AMI abmelden, dann die zugehörigen Snapshots löschen. Das Abmelden löscht die Snapshots **nicht**.
```bash
# Snapshot-IDs merken, bevor das AMI weg ist
SNAP_IDS=$(aws ec2 describe-images --image-ids "$AMI_EIGEN" \
  --query 'Images[0].BlockDeviceMappings[].Ebs.SnapshotId' --output text)

aws ec2 deregister-image --image-id "$AMI_EIGEN"
for s in $SNAP_IDS; do aws ec2 delete-snapshot --snapshot-id "$s"; done
```

## Passende Policys
- [../../Policy/ec2/ec2-ebs-snapshot.md](../../Policy/ec2/ec2-ebs-snapshot.md)
- [../../Policy/ec2/ec2-nur-lesen.md](../../Policy/ec2/ec2-nur-lesen.md)
