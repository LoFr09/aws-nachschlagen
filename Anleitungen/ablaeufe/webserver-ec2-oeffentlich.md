[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Webserver auf EC2, öffentlich erreichbar, ohne SSH

**Dienst:** EC2, VPC · **Stichwörter:** ec2, webserver, httpd, apache, user data, benutzerdaten, instance-id, statusseite, port 80, kein ssh, port 22 zu, öffentliche ip, amazon linux 2023

## Ziel

Eine Instanz zeigt auf Port 80 eine Seite mit deinem Text und ihrer Instance-ID. Port 22 bleibt zu.

## Schritte

1. **VPC:** Standard-VPC nehmen. Gibt es keine: VPC, Subnetz, Internet Gateway anfügen, Route `0.0.0.0/0` zum Gateway, Route Table zuordnen.
2. **EC2 > Instances starten:** Amazon Linux 2023, kleiner Typ (z. B. `t3.micro`), ohne Schlüsselpaar.
3. **Netzwerk:** VPC und Subnetz wählen, **öffentliche IP ein**.
4. **Sicherheitsgruppe:** nur HTTP Port 80 von `0.0.0.0/0`. Die vorgeschlagene SSH-Regel entfernen.
5. **Erweiterte Details > Benutzerdaten:** Skript unten einfügen.
6. Starten und warten, bis die Statusprüfungen durch sind.

## Werte für Schritt 5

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

*Warum der Token:* Die Instanz fragt ihre eigene ID bei den Metadaten ab. IMDSv2 verlangt dafür zuerst einen Token.

## Prüfen, ob es geht

`http://ÖFFENTLICHE-IP` im Browser: Text und Instance-ID stehen da. Die ID mit der in der Konsole vergleichen.

## Typische Fehler

- Seite lädt ewig → Port 80 fehlt, keine öffentliche IP oder keine Route zum Internet Gateway.
- Verbindung abgelehnt → Skript läuft noch oder `dnf` hatte kein Internet. Instanz > Aktionen > Überwachen und Fehler beheben > Systemprotokoll ansehen.
- Skript geändert, nichts passiert → Benutzerdaten laufen nur beim ersten Start. Neue Instanz starten.
- Seite geht mit `https` nicht → `http` nehmen.

## Aufräumen

Instanz beenden, danach Sicherheitsgruppe und Schlüsselpaar löschen. Eigene VPC zuletzt.

## Mehr dazu

- [Webserver mit User Data, mit CLI](../ec2/webserver-mit-user-data-und-imdsv2.md)
- [Fehlersuche: Instanz nicht erreichbar](../vpc/fehlersuche-instanz-nicht-erreichbar.md)
