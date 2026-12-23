[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Eigene VPC mit öffentlicher und privater Instanz

**Dienst:** VPC, EC2 · **Stichwörter:** vpc, subnetz, öffentlich, privat, internet gateway, route table, routing-tabelle, ohne nat, private instanz, sg referenz, python http.server, curl intern, isoliert

## Ziel

Vorne eine Instanz, die aus dem Internet erreichbar ist. Hinten eine ohne öffentliche IP und ohne Internet, die nur aus der VPC antwortet.

## Schritte

1. **VPC** erstellen, z. B. `10.0.0.0/16`. Die CIDRs genau aus der Aufgabe nehmen.
2. **Zwei Subnetze**, z. B. `10.0.1.0/24` öffentlich und `10.0.11.0/24` privat.
3. **Internet Gateway** erstellen und an die VPC anfügen.
4. **Zwei Route Tables:**
   - öffentlich: Route `0.0.0.0/0` zum Internet Gateway, dem öffentlichen Subnetz zuordnen
   - privat: nur `local`, dem privaten Subnetz zuordnen
   *Warum eine eigene private:* Sonst gilt die Haupt-Route-Table. Trägt dort später jemand eine Internet-Route ein, ist das Subnetz offen.
5. **Zwei Sicherheitsgruppen:**
   - öffentlich: Port 80 von `0.0.0.0/0`
   - privat: Port 80 **von der Sicherheitsgruppe der öffentlichen Instanz**, nicht von deiner eigenen IP
6. **Öffentliche Instanz:** öffentliche IP ein, Skript aus [Webserver auf EC2](webserver-ec2-oeffentlich.md). Für den Test eine Rolle mit `AmazonSSMManagedInstanceCore` anhängen.
7. **Private Instanz:** öffentliche IP aus, Skript unten.

## Werte für Schritt 7

`dnf install` geht hier **nicht**, weil das Subnetz kein Internet hat. Python ist auf Amazon Linux 2023 schon da.

```bash
#!/bin/bash
mkdir -p /var/www/html
echo "PRIVATER-TEXT" > /var/www/html/index.html
cd /var/www/html && nohup python3 -m http.server 80 >/var/log/webseite.log 2>&1 &
```

Diese Kurzform überlebt keinen Neustart. Die Version als Dienst steht unter «Mehr dazu».

## Prüfen, ob es geht

1. `http://ÖFFENTLICHE-IP` im Browser zeigt den öffentlichen Text.
2. Mit Session Manager auf die öffentliche Instanz, dann:

```bash
curl -i -m 5 http://10.0.11.10/
# private IP der zweiten Instanz einsetzen, erwartet: 200 und der private Text
```

## Typische Fehler

- `curl` auf die private Instanz hängt → ihre Sicherheitsgruppe lässt Port 80 nicht von der Gruppe der öffentlichen Instanz zu.
- `curl` meldet «Connection refused» → auf der privaten Instanz läuft kein Webserver, meist wegen `dnf` ohne Internet.
- Öffentliche Instanz nicht erreichbar → öffentliche IP, Route und Zuordnung der Route Table prüfen.
- Nach Stoppen und Starten geht die alte Adresse nicht → die öffentliche IP hat gewechselt.

## Aufräumen

Instanzen beenden, Sicherheitsgruppen (die private zuerst, weil sie auf die andere verweist), Subnetze, Route Tables, Internet Gateway trennen und löschen, VPC.

## Mehr dazu

- [Webserver im privaten Subnetz ohne Internet](../ec2/webserver-im-privaten-subnetz-ohne-internet.md)
- [VPC mit Subnetzen, mit CLI](../vpc/eigene-vpc-mit-subnetzen-anlegen.md)
- [Session Manager statt SSH](../ssm/session-manager-statt-ssh.md)
