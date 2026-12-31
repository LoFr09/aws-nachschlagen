[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Hilfe: Load Balancer meldet 502, 503 oder 504

## Ziel
Im Browser steht 502, 503 oder 504. Die Zahl sagt dir, wo du suchen musst.

## Zuerst: nachsehen
EC2 → **Target Groups** → deine Gruppe → Tab **Targets**. Steht ein Server auf `unhealthy`? Dann [hier weiter](hilfe-server-ist-unhealthy-health-check.md).

## Fall 1: 503, kein Server da
```
503 Service Temporarily Unavailable
```
**Das heisst:** Der Load Balancer hat keinen Server, dem er die Anfrage geben kann.

**Das machst du:** Ist die Liste leer, Server eintragen oder die [Auto Scaling Group verbinden](../auto-scaling/mehrere-server-hinter-einem-load-balancer.md). Steht `unused`, beim Load Balancer die Zone einschalten und unter **Listeners and rules** die Regel prüfen.

## Fall 2: 502, Server antwortet kaputt
```
502 Bad Gateway
```
**Das heisst:** Der Load Balancer erreicht den Server, bekommt aber keine brauchbare Antwort.

**Das machst du:** Auf dem Server prüfen, ob der Webserver läuft und auf welchem Port (Befehle unten). Bei Lambda die [Antwort prüfen](funktion-hinter-dem-load-balancer-lambda.md).

## Fall 3: 504, Server antwortet zu spät
```
504 Gateway Time-out
```
**Das heisst:** Es kommt nichts zurück. Meistens blockiert die Firewall.

**Das machst du:** In der Security Group des Servers den Port vom Load Balancer erlauben. Ist der Server nur langsam: Load Balancer → **Attributes** → **Connection idle timeout** erhöhen.

## Auf dem Server testen
Server auswählen → **Connect** → **Session Manager**:
```bash
sudo ss -tlnp                 # Welcher Port ist offen?
curl -i http://localhost/     # Antwortet der Webserver?
```
Kommt hier `200`, ist der Server gut. Dann liegt es an Firewall, Port oder Regel.

## Seltener
- 502 nur beim Austauschen von Servern: [Deregistration Delay](server-sanft-wegnehmen-deregistration-delay.md) erhöhen.
- 502 ab und zu: Keep-Alive am Webserver länger als 60 Sekunden stellen.
- 504 trotz offener Firewall: [Network ACL](../vpc/firewall-fuer-ein-ganzes-subnetz-network-acl.md) muss `1024-65535` zurück erlauben.
- `500`: Meistens die Anwendung. Log auf dem Server lesen.

## Prüfen
Seite 10-mal laden: kein Fehler.

## Aufräumen
Geänderten **Connection idle timeout** zurück auf `60`. Der Load Balancer kostet weiter.

## Mehr dazu
[Load Balancer einfach erklärt](einfach-erklaert.md) · [Access Logs](alle-anfragen-aufschreiben-access-logs.md) · [AWS: ALB-Fehler](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html)

---

**Dienst:** Elastic Load Balancing · **Stichwörter:** 502 bad gateway, 503 service unavailable, 504 gateway timeout, alb fehler, target health, idle timeout, HTTPCode_ELB_5XX_Count, HTTPCode_Target_5XX_Count, Target.Timeout, Fehlersuche
