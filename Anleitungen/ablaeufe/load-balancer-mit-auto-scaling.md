[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Load Balancer mit Auto Scaling über zwei Zonen

**Dienst:** ELB, EC2 Auto Scaling · **Stichwörter:** alb, load balancer, auto scaling group, asg, target group, zielgruppe, launch template, startvorlage, zwei az, health check, /health, elb health check, unhealthy, 502, 504, min max desired

## Ziel
Ein Load Balancer verteilt Besucher auf zwei Server in zwei Zonen (getrennte Standorte). Auto Scaling ersetzt kranke Server. Direkt aus dem Internet kommt niemand auf die Server.

## Schritte
Reihenfolge einhalten.

1. **VPC:** zwei Subnetze in **zwei verschiedenen Zonen**, beide mit Route zum Internet Gateway. Bei beiden «Öffentliche IPv4-Adresse automatisch zuweisen» einschalten. Sonst lädt `dnf` nichts.
2. **Zwei Sicherheitsgruppen** (Firewalls):
   - Load Balancer: Port 80 von `0.0.0.0/0`
   - Instanzen: Port 80 **nur von der Gruppe des Load Balancers**
3. **Startvorlage** (Bauplan für Server): Amazon Linux 2023, Gruppe der Instanzen, Benutzerdaten unten.
4. **Zielgruppe** (Liste der Server): Typ Instances, HTTP 80, Health-Check-Pfad `/health`. **Keine Instanzen von Hand registrieren.**
5. **Application Load Balancer:** internetfähig, beide Subnetze, seine Gruppe, Listener 80 auf die Zielgruppe.
6. **Auto-Scaling-Gruppe:** Startvorlage, beide Subnetze, vorhandene Zielgruppe anfügen, **ELB-Zustandsprüfung einschalten**, Minimum 2, Gewünscht 2, Maximum 4.

```bash
#!/bin/bash
dnf install -y httpd
echo OK > /var/www/html/health
echo "<h1>MEIN-TEXT</h1>" > /var/www/html/index.html
systemctl enable --now httpd
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| andere Prüfseite | Pfad in Schritt 4 **und** Datei im Skript |
| Server in privaten Subnetzen | [NAT Gateway](../vpc/nat-gateway-fuer-private-subnetze.md), Load Balancer bleibt öffentlich |
| mehr Server bei Last | [Alarm mit Mail und Skalierung](alarm-mit-mail-und-skalierung.md) |
| neue Version ausrollen | neue Vorlagenversion, dann [Instance Refresh](../auto-scaling/instance-refresh.md) |

## Prüfen
1. Zielgruppe: 2 Ziele `healthy`, in zwei Zonen.
2. `http://DNS-NAME-DES-LB/` zeigt den Text.
3. `http://ÖFFENTLICHE-IP-EINER-INSTANZ` lädt **nicht**. Das ist richtig so.

## Typische Fehler
- Lädt ewig → Gruppe des Load Balancers lässt Port 80 nicht zu.
- `504` → Gruppe der Instanzen prüfen.
- `502` → kein Webserver, meist fehlte das Internet beim Start.
- `503` → Zielgruppe ist leer. Mit der Auto-Scaling-Gruppe verbinden.

## Aufräumen
Auto-Scaling-Gruppe **zuerst**, sonst startet sie neue Server. Dann Load Balancer, Zielgruppe, Startvorlage, Sicherheitsgruppen, VPC. Server und Load Balancer kosten laufend.

## Mehr dazu
[Auto-Scaling-Gruppe hinter Load Balancer](../auto-scaling/asg-mit-launch-template-hinter-alb.md) · [Health Check: Fehler finden](../elb/health-check-einstellen-und-fehler-finden.md)
