[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Load Balancer mit Auto Scaling über zwei Zonen

**Dienst:** ELB, EC2 Auto Scaling · **Stichwörter:** alb, load balancer, auto scaling group, asg, target group, zielgruppe, launch template, startvorlage, zwei az, health check, /health, elb health check, unhealthy, 502, 504, min max desired

## Ziel

Ein Load Balancer verteilt auf zwei Instanzen in zwei Zonen. Kranke Instanzen werden ersetzt. Direkt aus dem Internet kommt niemand auf die Instanzen.

## Schritte

Diese Reihenfolge einhalten, jeder Schritt braucht den vorherigen.

1. **VPC:** zwei Subnetze in **zwei verschiedenen Zonen**, beide mit Route zum Internet Gateway. Bei beiden «Öffentliche IPv4-Adresse automatisch zuweisen» einschalten.
   *Warum:* Ohne öffentliche IP kann `dnf` kein `httpd` laden, auch wenn die Route stimmt.
2. **Zwei Sicherheitsgruppen:**
   - Load Balancer: Port 80 von `0.0.0.0/0`
   - Instanzen: Port 80 **nur von der Gruppe des Load Balancers**
3. **Startvorlage:** Amazon Linux 2023, Gruppe der Instanzen, Benutzerdaten unten.
4. **Zielgruppe:** Typ Instances, HTTP 80, Health-Check-Pfad `/health`. **Keine Instanzen von Hand registrieren.**
5. **Application Load Balancer:** internetfähig, beide Subnetze, Gruppe des Load Balancers, Listener 80 auf die Zielgruppe.
6. **Auto-Scaling-Gruppe:** Startvorlage, beide Subnetze, vorhandene Zielgruppe anfügen, **ELB-Zustandsprüfung einschalten**, z. B. Minimum 2, Gewünscht 2, Maximum 4.

## Werte für Schritt 3

```bash
#!/bin/bash
dnf install -y httpd
echo OK > /var/www/html/health
echo "<h1>MEIN-TEXT</h1>" > /var/www/html/index.html
systemctl enable --now httpd
```

*Warum `/health`:* Der Load Balancer ruft genau diesen Pfad auf. Fehlt die Datei, kommt 404 und die Instanz gilt als krank.

## Prüfen, ob es geht

1. Zielgruppe: 2 Ziele, beide `healthy`, in zwei Zonen.
2. `http://DNS-NAME-DES-LB/` zeigt den Text, `/health` zeigt `OK`.
3. `http://ÖFFENTLICHE-IP-EINER-INSTANZ` lädt **nicht**. Das ist richtig so.

## Typische Fehler

- LB lädt ewig → Gruppe des Load Balancers lässt Port 80 nicht von überall zu.
- `504` → LB erreicht die Instanzen nicht, Gruppe der Instanzen prüfen.
- `502` → Instanz erreichbar, aber kein Webserver. Meist fehlte das Internet für `dnf`.
- `503` → keine Ziele in der Zielgruppe, ASG ist nicht mit ihr verbunden.
- ELB-Haken in der ASG ist grau → zuerst die Zielgruppe mit der ASG verbinden.
- Vorlage geändert, alte Instanzen bleiben → neue Version als Standard setzen, dann Instance Refresh starten oder die alten Instanzen beenden.

## Aufräumen

Auto-Scaling-Gruppe zuerst (sonst startet sie Instanzen neu), dann Load Balancer, Zielgruppe, Startvorlage, Sicherheitsgruppen, VPC. Lässt sich die Zielgruppe nicht löschen, kurz warten und nochmals versuchen.

## Mehr dazu

- [ASG hinter ALB, mit CLI](../auto-scaling/asg-mit-launch-template-hinter-alb.md)
- [Health Check: Fehler finden](../elb/health-check-einstellen-und-fehler-finden.md)
- [Instance Refresh](../auto-scaling/instance-refresh.md)
- Weiter mit: [Alarm mit Mail und Skalierung](alarm-mit-mail-und-skalierung.md)
