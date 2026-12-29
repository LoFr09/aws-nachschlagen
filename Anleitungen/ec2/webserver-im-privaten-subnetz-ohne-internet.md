[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Webserver im privaten Subnetz ohne Internet (Python statt httpd)

**Dienst:** EC2 · **Stichwörter:** privates subnetz, private subnet, kein internet, ohne nat, ohne öffentliche ip, user data, python, http.server, httpd fehlt, dnf scheitert, curl error 28, timeout, unable to find a match, systemd, get-console-output, systemlog, nur aus der vpc erreichbar

## Ziel
Ein Webserver ohne Internet, erreichbar nur aus der eigenen VPC (Netz). `dnf install httpd` scheitert hier. Python ist auf Amazon Linux 2023 schon da und liefert die Seite aus.

## Voraussetzungen
- [VPC mit öffentlichem und privatem Subnet](../vpc/eigene-vpc-mit-subnetzen-anlegen.md)
- Eine öffentliche Instanz (Server) zum Testen
- [Security Group](../vpc/security-groups-mit-sg-referenz.md) (Firewall) `privat-sg`: Port 80, Source = Security Group der **öffentlichen Instanz**

**User Data (Startskript):**
```bash
#!/bin/bash
mkdir -p /var/www/html
echo "<h1>PRIVATE-OK</h1>" > /var/www/html/index.html
# Als Dienst, damit er nach einem Neustart wieder läuft
cat > /etc/systemd/system/webseite.service <<'UNIT'
[Unit]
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

## Schritte in der Konsole
1. EC2 → **Launch instances**, Name `privat-web`.
2. Amazon Linux 2023, `t3.micro`, kein Key Pair.
3. **Network settings** → **Edit**: eigene VPC, **privates** Subnet.
4. **Auto-assign public IP:** **Disable**. Security Group `privat-sg`.
5. **Advanced details** → **User data**: Skript einfügen.
6. **Launch instance**. Die private IP notieren.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| anderer Port | `80` im Skript und in der Security Group |
| Apache ist Pflicht | [eigenes AMI](ami-aus-instanz-erstellen.md) mit Apache oder [NAT Gateway](../vpc/nat-gateway-fuer-private-subnetze.md) (kostet) |

## Prüfen
Auf der öffentlichen Instanz (**Connect** → **Session Manager**): `curl http://PRIVATE-IP` zeigt `PRIVATE-OK`.

## Typische Fehler
- `curl` hängt → Source in `privat-sg` ist falsch.
- «Connection refused» → Skript lief nicht. **Actions** → **Monitor and troubleshoot** → **Get system log** lesen.
- `ping` geht nicht → Normal, die Firewall erlaubt nur Port 80.
- Skript geändert, nichts passiert → Neue Instanz starten.

## Aufräumen
Instanzen beenden (sie kosten), dann `privat-sg`, dann die VPC löschen.

## Mehr dazu
[EC2 einfach erklärt](einfach-erklaert.md) · [AWS: Python in AL2023](https://docs.aws.amazon.com/linux/al2023/ug/python.html)
