[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Webserver auf EC2, öffentlich erreichbar, ohne SSH

**Dienst:** EC2, VPC · **Stichwörter:** ec2, webserver, httpd, apache, user data, benutzerdaten, instance-id, statusseite, port 80, kein ssh, port 22 zu, öffentliche ip, amazon linux 2023

## Ziel
Ein Server zeigt im Internet eine Seite mit deinem Text und seiner Instance-ID (eindeutige Nummer). Port 22 für SSH (Fernzugriff) bleibt zu.

## Schritte
1. **VPC** (Netz): Standard-VPC nehmen. Gibt es keine: [eigene anlegen](../vpc/eigene-vpc-mit-subnetzen-anlegen.md).
2. **EC2 > Instances starten:** Amazon Linux 2023, kleiner Typ, z. B. `t3.micro`, ohne Schlüsselpaar.
3. **Netzwerk:** VPC und öffentliches Subnetz wählen, **öffentliche IP ein**.
4. **Sicherheitsgruppe** (Firewall): nur HTTP Port 80 von `0.0.0.0/0`. Die vorgeschlagene SSH-Regel entfernen.
5. **Erweiterte Details > Benutzerdaten:** Skript unten einfügen.
6. Starten und warten, bis die Statusprüfungen durch sind.

```bash
#!/bin/bash
dnf install -y httpd
systemctl enable --now httpd
TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
ID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/instance-id)
echo "<h1>MEIN-TEXT $ID</h1>" > /var/www/html/index.html
```

Der Token ist Pflicht, sonst gibt der Server seine ID nicht heraus.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nur Text, keine ID | im Skript die Zeilen `TOKEN` und `ID` samt Folgezeile und `$ID` weglassen |
| Zone statt ID anzeigen | `instance-id` durch `placement/availability-zone` ersetzen |
| Zugriff auf den Server nötig | [Session Manager](../ssm/session-manager-statt-ssh.md), Port 22 bleibt zu |
| zwei Server, ausfallsicher | [Load Balancer mit Auto Scaling](load-balancer-mit-auto-scaling.md) |

## Prüfen
`http://ÖFFENTLICHE-IP` im Browser zeigt Text und ID. Die ID ist gleich wie in der Konsole.

## Typische Fehler
- Lädt ewig → Port 80, öffentliche IP oder Route zum Internet Gateway fehlt. `http` nehmen, nicht `https`.
- Verbindung abgelehnt → Skript läuft noch, oder es war kein Internet da. **Aktionen > Überwachen und Fehler beheben > Systemprotokoll** ansehen.
- Skript geändert, nichts passiert → es läuft nur beim ersten Start. Neue Instanz starten.

## Aufräumen
Instanz beenden (sie kostet laufend), dann Sicherheitsgruppe. Eigene VPC zuletzt.

## Mehr dazu
[Webserver mit User Data](../ec2/webserver-mit-user-data-und-imdsv2.md) · [Instanz nicht erreichbar](../vpc/fehlersuche-instanz-nicht-erreichbar.md)
