[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Webserver im privaten Subnetz ohne Internet (Python statt httpd)

**Dienst:** EC2 · **Stichwörter:** privates subnetz, private subnet, kein internet, ohne nat, ohne öffentliche ip, user data, python, http.server, httpd fehlt, dnf scheitert, curl error 28, timeout, unable to find a match, systemd, get-console-output, systemlog, nur aus der vpc erreichbar

## Ziel

Eine Instanz im privaten Subnetz (Route Table nur `local`, kein NAT, keine öffentliche IP) liefert auf Port 80 eine Seite aus. Erreichbar ist sie nur aus der VPC, zum Beispiel von einer öffentlichen Instanz im selben VPC.

## Das Problem zuerst verstehen

`dnf install -y httpd` lädt das Paket aus dem Internet. Ohne Route nach `0.0.0.0/0` läuft das ins Leere. Im Systemlog sieht das so aus:

```
cloud-init: Curl error (28): Timeout was reached for https://al2023-repos-eu-central-1-....s3.dualstack.eu-central-1.amazonaws.com/...
cloud-init: Error: Unable to find a match: httpd
cloud-init: Failed to enable unit: Unit file httpd.service does not exist.
```

Darum fehlt der Webserver, obwohl das User-Data-Skript richtig geschrieben ist. Die Zeilen nach `dnf` laufen zwar noch, aber ohne Apache liefert niemand die `index.html` aus.

**Merksatz:** In einem Subnetz ohne Internet nur Programme verwenden, die schon auf dem Image sind.

## Voraussetzungen

- Eigene VPC mit öffentlichem und privatem Subnetz: [../vpc/eigene-vpc-mit-subnetzen-anlegen.md](../vpc/eigene-vpc-mit-subnetzen-anlegen.md)
- Security Group der privaten Instanz: Port 80 **von der Security Group der öffentlichen Instanz**, nicht von deiner eigenen IP. Siehe [../vpc/security-groups-mit-sg-referenz.md](../vpc/security-groups-mit-sg-referenz.md).
- Laut AWS-Doku liefert Amazon Linux 2023 Python 3 als `/usr/bin/python3` (Version 3.9) mit. Quelle: <https://docs.aws.amazon.com/linux/al2023/ug/python.html> (abgerufen am 12.12.2026).

### Das User-Data-Skript (Weg A: Python)

```bash
#!/bin/bash
# Kein dnf: das private Subnetz hat kein Internet.
mkdir -p /var/www/html
cat > /var/www/html/index.html <<HTML
<html><body>
<h1>PRIVATE-OK</h1>
</body></html>
HTML

# Als systemd-Dienst, damit der Server auch nach einem Neustart läuft
cat > /etc/systemd/system/webseite.service <<UNIT
[Unit]
Description=Einfacher Webserver mit Python
After=network-online.target

[Service]
ExecStart=/usr/bin/python3 -m http.server 80 --directory /var/www/html
Restart=always

[Install]
WantedBy=multi-user.target
UNIT

systemctl daemon-reload
systemctl enable --now webseite
```

Port 80 ist ein privilegierter Port. User Data läuft als root, deshalb geht das hier ohne `sudo`.

Kurzform ohne systemd, wenn es schnell gehen muss (überlebt keinen Neustart):

```bash
cd /var/www/html && nohup python3 -m http.server 80 >/var/log/webseite.log 2>&1 &
```

### Weg B: S3 Gateway Endpoint (nicht getestet)

Die Adresse im Log zeigt, dass die AL2023-Pakete von S3 kommen. Ein S3 Gateway Endpoint an der privaten Route Table könnte `dnf` darum ohne Internet möglich machen. Er trägt eine Route mit Prefix List ein (`pl-...`), keine Route nach `0.0.0.0/0`. Die Seite der AWS-Doku zu den AL2023-Repos sagt dazu nichts (nachgelesen am 12.12.2026), und ausprobiert ist es noch nicht. Anleitung zum Endpoint: [../vpc/vpc-endpoints-s3-und-ssm.md](../vpc/vpc-endpoints-s3-und-ssm.md).

## Schritte in der Konsole

1. EC2 → **Launch instances**, Name z. B. `privat-web`.
2. Amazon Linux 2023, `t3.micro`, kein Key Pair.
3. **Network settings** → **Edit**: eigene VPC, **privates** Subnetz, **Auto-assign public IP: Disable**.
4. Security Group: die mit Port 80 von der SG der öffentlichen Instanz.
5. **Advanced details** → **User data**: Skript von oben.
6. **Launch instance**. Die private IP aus den Details notieren.

## Schritte mit der CLI

```bash
AMI_ID=$(aws ssm get-parameter \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --query Parameter.Value --output text)

# PRIV_A = privates Subnetz, PRIV_SG = SG mit Port 80 von der SG der öffentlichen Instanz
PRIV_ID=$(aws ec2 run-instances \
  --image-id "$AMI_ID" --instance-type t3.micro \
  --subnet-id "$PRIV_A" --security-group-ids "$PRIV_SG" \
  --no-associate-public-ip-address \
  --metadata-options HttpTokens=required,HttpEndpoint=enabled \
  --user-data file://userdata-privat.sh \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=privat-web}]' \
  --query 'Instances[0].InstanceId' --output text)

aws ec2 wait instance-running --instance-ids "$PRIV_ID"
PRIV_IP=$(aws ec2 describe-instances --instance-ids "$PRIV_ID" \
  --query 'Reservations[0].Instances[0].PrivateIpAddress' --output text)
echo "$PRIV_IP"
```

## Prüfen, ob es geht

Keine öffentliche IP:
```bash
aws ec2 describe-instances --instance-ids "$PRIV_ID" \
  --query 'Reservations[0].Instances[0].PublicIpAddress'
```
Erwartet: `null`.

Von der öffentlichen Instanz aus (Session Manager, Konsole **Connect**):
```bash
curl -s -o /dev/null -w '%{http_code}\n' http://<private-ip>
curl -s http://<private-ip>
```
Erwartet: `200` und `PRIVATE-OK`.

Auf die private Instanz selbst kommst du ohne Internet oder SSM-Endpoints nicht per Session Manager. Den Start siehst du trotzdem im **Systemlog**: Konsole → Instanz → **Actions** → **Monitor and troubleshoot** → **Get system log**, oder per CLI:

```bash
aws ec2 get-console-output --instance-id "$PRIV_ID" --latest --output text \
  | grep -a -i -E "error|failed|timed out|cloud-init.*finished"
```

## Was mich aufgehalten hat

- `dnf install httpd` im privaten Subnetz geschrieben. Lief ohne Fehlermeldung an, aber es kam nie ein Webserver. Erst das Systemlog zeigte den Timeout zum Paket-Server.
- Security Group der privaten Instanz erlaubte Port 80 nur von der eigenen Heim-IP. Die öffentliche Instanz kam darum nicht durch, `curl` hing ohne Antwort. Quelle muss die **SG der öffentlichen Instanz** sein.
- Skript nachträglich korrigiert und Instanz neu gestartet bringt nichts: User Data läuft nur beim ersten Start. Neue Instanz starten.

## Typische Fehler

- `curl` von der öffentlichen Instanz hängt (Timeout) → SG der privaten Instanz lässt die öffentliche nicht rein → Inbound 80 mit Quelle = SG der öffentlichen Instanz.
- `curl` meldet «Connection refused» → Paket kommt an, aber kein Webserver läuft → Systemlog lesen, meist `dnf` gescheitert.
- `ping` geht nicht, obwohl HTTP geht → die SG erlaubt kein ICMP. Das ist normal und kein Fehler im Netz.
- Öffentliche IP der öffentlichen Instanz hat sich geändert → nach Stop und Start bekommt sie eine neue Auto-assign-IP. Eine feste Adresse gibt es nur mit Elastic IP.

## Aufräumen

Reihenfolge, sonst meldet AWS `DependencyViolation`: Instanzen terminieren → Regeln mit SG-Verweis entfernen → Security Groups → Subnetze → Route Tables → Internet Gateway lösen und löschen → VPC. Details: [../vpc/eigene-vpc-mit-subnetzen-anlegen.md](../vpc/eigene-vpc-mit-subnetzen-anlegen.md) und [../vpc/security-groups-mit-sg-referenz.md](../vpc/security-groups-mit-sg-referenz.md).

```bash
aws ec2 terminate-instances --instance-ids "$PRIV_ID"
aws ec2 wait instance-terminated --instance-ids "$PRIV_ID"
```

## Passende Policys

- [../../Policy/ec2/ec2-ssm-session-manager.md](../../Policy/ec2/ec2-ssm-session-manager.md)
