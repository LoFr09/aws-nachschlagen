[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Webserver mit User Data starten, der seine Instance-ID zeigt

**Dienst:** EC2 · **Stichwörter:** ec2, run-instances, user data, benutzerdaten, webserver, apache, httpd, dnf, amazon linux 2023, instance-id, imdsv2, kein key pair, öffentliche ip, startseite

## Ziel
Ein Server (Instanz) installiert beim ersten Start selbst einen Webserver. Die Seite zeigt seine Instance-ID.

## Voraussetzungen
- [VPC mit öffentlichem Subnet](../vpc/eigene-vpc-mit-subnetzen-anlegen.md) (Netz mit Weg ins Internet)
- [Security Group `web-sg`](security-group-webserver-ohne-ssh.md) (Firewall) mit Port 80
- [Rolle `web-ec2-rolle`](../iam/rolle-fuer-ec2-mit-instance-profile.md) mit `AmazonSSMManagedInstanceCore`. **Zuerst anlegen**, das Startskript läuft nur einmal.

**User Data (Startskript):**
```bash
#!/bin/bash
dnf install -y httpd
systemctl enable --now httpd
# Token holen, dann Instance-ID abfragen (IMDSv2)
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
ID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/instance-id)
echo "<h1>Instance-ID: $ID</h1>" > /var/www/html/index.html
```

## Schritte in der Konsole
1. EC2 → **Instances** → **Launch instances**, **Name:** `web-1`.
2. **Application and OS Images:** Amazon Linux 2023 AMI.
3. **Instance type:** `t3.micro`.
4. **Key pair (login):** «Proceed without a key pair».
5. **Network settings** → **Edit**: eigene VPC, öffentliches Subnet.
6. **Auto-assign public IP:** «Enable».
7. **Firewall:** «Select existing security group» → `web-sg`.
8. **Advanced details:** **IAM instance profile** `web-ec2-rolle`.
9. **Metadata version:** «V2 only (token required)».
10. **User data:** Skript einfügen → **Launch instance**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| eigener Text | Text in der `echo`-Zeile |
| Zone oder IP anzeigen | [andere Metadaten](imdsv2-metadaten-mit-token-abfragen.md) |
| kein Internet | [Python statt httpd](webserver-im-privaten-subnetz-ohne-internet.md) |

## Prüfen
Zwei bis drei Minuten warten. `http://` und die **Public IPv4 address** öffnen: Die Seite zeigt `i-…`.

## Typische Fehler
- Seite lädt endlos → `web-sg` mit Port 80 fehlt.
- «Verbindung verweigert» → Installation gescheitert, oft ohne öffentliche IP: [Fehler finden](user-data-fehler-finden.md).
- `403` oder ID fehlt → Token-Zeilen und `index.html` prüfen.
- Skript geändert, nichts passiert → Neue Instanz starten.

## Aufräumen
**Instance state** → **Terminate (delete) instance**. Sie kostet, solange sie läuft.

## Mehr dazu
[EC2 einfach erklärt](einfach-erklaert.md) · [Policy: PassRole](../../Policy/iam/iam-passrole.md) · [AWS: User Data](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html)
