[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Eigene VPC mit öffentlicher und privater Instanz

**Dienst:** VPC, EC2 · **Stichwörter:** vpc, subnetz, öffentlich, privat, internet gateway, route table, routing-tabelle, ohne nat, private instanz, sg referenz, python http.server, curl intern, isoliert

## Ziel
Vorne steht ein Server, den alle im Internet sehen. Hinten steht einer ohne Internet. Er antwortet nur dem vorderen.

## Schritte
1. **VPC** (eigenes Netz) erstellen, z. B. `10.0.0.0/16`. Bereiche genau aus der Aufgabe nehmen.
2. **Zwei Subnetze** (Teilnetze), z. B. `10.0.1.0/24` öffentlich und `10.0.11.0/24` privat.
3. **Internet Gateway** (Tor zum Internet) erstellen und an die VPC anfügen.
4. **Zwei Route Tables** (Wegweiser):
   - öffentlich: `0.0.0.0/0` zum Internet Gateway, dem öffentlichen Subnetz zuordnen
   - privat: nichts eintragen, dem privaten Subnetz zuordnen
5. **Zwei Sicherheitsgruppen** (Firewalls):
   - öffentlich: Port 80 von `0.0.0.0/0`
   - privat: Port 80 **von der öffentlichen Sicherheitsgruppe**, nicht von deiner IP
6. **Öffentliche Instanz:** öffentliche IP ein, Skript aus [Webserver auf EC2](webserver-ec2-oeffentlich.md). Rolle mit `AmazonSSMManagedInstanceCore` anhängen, für den Test.
7. **Private Instanz:** Amazon Linux 2023, öffentliche IP aus, dieses Skript bei Benutzerdaten:

```bash
#!/bin/bash
mkdir -p /var/www/html
echo "PRIVATER-TEXT" > /var/www/html/index.html
cd /var/www/html && nohup python3 -m http.server 80 >/var/log/webseite.log 2>&1 &
```

`dnf install` geht hier nicht, Python ist schon da. Nach einem Neustart läuft die Seite nicht mehr. Muss sie das, nimm [diese Version](../ec2/webserver-im-privaten-subnetz-ohne-internet.md).

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| privat braucht Updates | [NAT Gateway](../vpc/nat-gateway-fuer-private-subnetze.md) |
| privat ist eine Datenbank | Port `3306` oder `5432` statt 80 |
| zwei Zonen | [VPC mit vier Subnetzen](../vpc/eigene-vpc-mit-subnetzen-anlegen.md) |

## Prüfen
1. `http://ÖFFENTLICHE-IP` im Browser zeigt den öffentlichen Text.
2. Öffentliche Instanz mit Session Manager öffnen, private IP einsetzen:

```bash
curl -m 5 http://10.0.11.10/
```
Erwartet: `PRIVATER-TEXT`.

## Typische Fehler
- `curl` hängt → private Sicherheitsgruppe hat die falsche Quelle.
- «Connection refused» → auf der privaten Instanz läuft kein Webserver. Skript prüfen.
- Öffentliche Seite lädt nicht → öffentliche IP, Route und Zuordnung prüfen.
- Nach Stoppen und Starten → die öffentliche IP hat gewechselt.

## Aufräumen
Instanzen beenden (sie kosten laufend), private Sicherheitsgruppe zuerst löschen, dann die VPC.

## Mehr dazu
[VPC einfach erklärt](../vpc/einfach-erklaert.md) · [Session Manager statt SSH](../ssm/session-manager-statt-ssh.md)
