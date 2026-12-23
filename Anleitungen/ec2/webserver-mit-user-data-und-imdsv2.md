[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Webserver mit User Data starten, der seine Instance-ID zeigt

**Dienst:** EC2 · **Stichwörter:** ec2, run-instances, user data, benutzerdaten, webserver, apache, httpd, dnf, amazon linux 2023, instance-id, imdsv2, kein key pair, öffentliche ip, startseite

## Ziel
Eine Amazon-Linux-2023-Instanz, die beim ersten Start Apache installiert und eine Seite mit ihrer eigenen Instance-ID ausliefert. Kein Key Pair, kein SSH, IMDSv2 required, Zugriff über Session Manager.

## Voraussetzungen
- VPC mit öffentlichem Subnet, Internet Gateway und Route `0.0.0.0/0`: [../vpc/eigene-vpc-mit-subnetzen-anlegen.md](../vpc/eigene-vpc-mit-subnetzen-anlegen.md)
- Security Group mit Port 80: [security-group-webserver-ohne-ssh.md](security-group-webserver-ohne-ssh.md)
- Instance Profile mit `AmazonSSMManagedInstanceCore`, hier `web-ec2-rolle` genannt: [../iam/rolle-fuer-ec2-mit-instance-profile.md](../iam/rolle-fuer-ec2-mit-instance-profile.md). **Rolle zuerst bauen.** User Data läuft nur beim ersten Start. Fehlt die Rolle dann, scheitern AWS-Befehle im Skript und werden nie wiederholt.
- Den Zweischritt mit Token verstehen: [imdsv2-metadaten-mit-token-abfragen.md](imdsv2-metadaten-mit-token-abfragen.md)

### Das User-Data-Skript (für Konsole und CLI)
Als Datei `userdata.sh` speichern (für die CLI) oder in der Konsole ins Feld **User data** kopieren.
```bash
#!/bin/bash
# Läuft beim ersten Start als root, also kein sudo nötig.
# Ausgabe und Fehler stehen danach in /var/log/cloud-init-output.log
dnf install -y httpd
systemctl enable --now httpd

# IMDSv2 Schritt 1: Token holen (PUT, Header mit Dauer in Sekunden)
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")

# IMDSv2 Schritt 2: Mit dem Token fragen (GET, Header mit dem Token)
INSTANCE_ID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/instance-id)
AZ=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/placement/availability-zone)

# Startseite schreiben. Ohne index.html antwortet Apache mit 403.
cat > /var/www/html/index.html <<HTML
<html><body>
<h1>Instance-ID: $INSTANCE_ID</h1>
<p>Availability Zone: $AZ</p>
</body></html>
HTML
```
Hinweise: Die erste Zeile muss `#!/bin/bash` sein. Amazon Linux 2023 nimmt `dnf`, nicht `yum`, und `amazon-linux-extras` gibt es dort nicht.

## Schritte in der Konsole
1. EC2 → **Instances** → **Launch instances**.
2. **Name:** `web-1`.
3. **Application and OS Images:** Amazon Linux 2023 AMI.
4. **Instance type:** `t3.micro`.
5. **Key pair (login):** «Proceed without a key pair».
6. **Network settings** → **Edit**: eigene VPC, öffentliches Subnet, **Auto-assign public IP** auf «Enable». **Firewall:** «Select existing security group» → `web-sg`.
7. **Advanced details:**
   - **IAM instance profile:** `web-ec2-rolle`
   - **Metadata version:** «V2 only (token required)»
   - **User data:** Skript von oben einfügen.
8. **Launch instance**. Zwei bis drei Minuten warten, dann die **Public IPv4 address** im Browser mit `http://` öffnen.

Checkliste vor dem Klick auf Launch: VPC · Subnet · Public IP · Security Group · Rolle · IMDSv2 · Key Pair.

## Schritte mit der CLI
```bash
# Aktuelles Amazon-Linux-2023-AMI über den öffentlichen SSM-Parameter holen
AMI_ID=$(aws ssm get-parameter \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --query Parameter.Value --output text)

# Werte aus den Voraussetzungen (Beispiele)
# PUB_A = öffentliches Subnet, WEB_SG = Security Group mit Port 80
INSTANCE_ID=$(aws ec2 run-instances \
  --image-id "$AMI_ID" \
  --instance-type t3.micro \
  --subnet-id "$PUB_A" \
  --security-group-ids "$WEB_SG" \
  --associate-public-ip-address \
  --iam-instance-profile Name=web-ec2-rolle \
  --metadata-options HttpTokens=required,HttpEndpoint=enabled \
  --user-data file://userdata.sh \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=web-1}]' \
  --count 1 \
  --query 'Instances[0].InstanceId' --output text)
# Kein --key-name: ohne Key Pair. run-instances kodiert die User Data selbst in base64.

aws ec2 wait instance-running --instance-ids "$INSTANCE_ID"

PUBLIC_IP=$(aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
echo "http://$PUBLIC_IP"
```

## Prüfen, ob es geht
```bash
curl -s "http://$PUBLIC_IP"
```
Erwartet: HTML mit `Instance-ID: i-...`. Die ID muss gleich `$INSTANCE_ID` sein.

Einstellungen prüfen:
```bash
aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].{IMDS:MetadataOptions.HttpTokens,Key:KeyName,Profil:IamInstanceProfile.Arn,SG:SecurityGroups[0].GroupName,IP:PublicIpAddress}'
```
Erwartet: `IMDS` = `required`, `Key` = `null`, `SG` = `web-sg`, `IP` gesetzt.

Läuft die Seite nicht: auf die Instanz per Session Manager und `sudo tail -50 /var/log/cloud-init-output.log` lesen.

## Typische Fehler
- Browser lädt endlos (Timeout) → Port 80 fehlt oder falsche Security Group → Security Group der Instanz prüfen.
- «Verbindung verweigert» → Apache läuft nicht, meist weil `dnf install` scheiterte → Log lesen.
- `dnf install` scheitert, Webserver fehlt → Instanz hat keine öffentliche IP (ein Internet Gateway allein genügt nicht) oder Subnet ohne Route zum Internet Gateway → Public IP aktivieren und neue Instanz starten.
- HTTP 403 mit Apache-Testseite → `index.html` fehlt. Die Instance-ID wurde nur abgefragt, nicht in die Datei geschrieben → Skript korrigieren.
- Seite zeigt `Instance-ID:` ohne Wert → Token-Schritt fehlt oder falscher Header → siehe [imdsv2-metadaten-mit-token-abfragen.md](imdsv2-metadaten-mit-token-abfragen.md).
- Skript geändert, aber nichts passiert → User Data läuft nur beim ersten Start. Neue Instanz starten statt neu booten.
- Skript läuft gar nicht → erste Zeile ist nicht `#!/bin/bash`.
- Instanz steht absichtlich im privaten Subnetz ohne Internet → `dnf` scheitert dort immer (Log: `Curl error (28)`, `Unable to find a match: httpd`) → Python statt httpd: [webserver-im-privaten-subnetz-ohne-internet.md](webserver-im-privaten-subnetz-ohne-internet.md).

## Aufräumen
```bash
aws ec2 terminate-instances --instance-ids "$INSTANCE_ID"
aws ec2 wait instance-terminated --instance-ids "$INSTANCE_ID"
```
Danach Security Group und Rolle löschen, falls nicht mehr gebraucht.

## Passende Policys
- [../../Policy/vertrauen/trust-ec2.md](../../Policy/vertrauen/trust-ec2.md)
- [../../Policy/ec2/ec2-ssm-session-manager.md](../../Policy/ec2/ec2-ssm-session-manager.md)
- [../../Policy/iam/iam-passrole.md](../../Policy/iam/iam-passrole.md)
- [../../Policy/ec2/ec2-nur-kleine-instanzen.md](../../Policy/ec2/ec2-nur-kleine-instanzen.md)
