[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Multivalue Answer: mehrere IPs, nur gesunde

**Dienst:** Route 53 · **Stichwörter:** route53, multivalue, multivalue answer, mehrere ips, health check, dns round robin, lastverteilung ohne load balancer, multivalueanswer, setidentifier, acht records

## Ziel
Ein Name liefert die IPs mehrerer Webserver. Fällt einer aus, verschwindet seine IP aus der Antwort.

Ist ein Load Balancer erlaubt, nimm den [ALB](../elb/alb-mit-target-group-anlegen.md). Er verteilt besser.

## Voraussetzungen
- Eine [Hosted Zone](hosted-zone-und-a-record.md) (Verzeichnis der Einträge). Kein einfacher A-Eintrag `www`.
- Drei Webserver mit öffentlicher IP, Port 80 aus dem Internet offen.

## Schritte in der Konsole
1. Route 53 → **Health checks** → **Create health check** → `web-1`, **Endpoint**, IP des ersten Servers, HTTP, Port 80, Path `/`.
2. Dasselbe für `web-2` und `web-3`.
3. **Hosted zones** → `example.com` → **Create record**.
4. Record name `www`, Typ **A**, Value **eine** IP, TTL `60`.
5. Routing policy **Multivalue answer**, Health check `web-1`, Record ID `web-1`.
6. **Add another record** → dasselbe für `web-2` und `web-3`.
7. **Create records**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| ein Hauptserver, ein Ersatz | [Failover](health-check-und-failover-routing.md) |
| nach Prozent verteilen | [Weighted](weighted-routing.md) |

## Prüfen
1. `nslookup www.example.com` zeigt alle drei IPs.
2. Auf einem Server `sudo systemctl stop httpd`. Nach einigen Minuten fehlt seine IP.

## Typische Fehler
- Kaputter Server bleibt drin → Health Check fehlt am Eintrag, oder alle sind krank. Dann kommen trotzdem IPs.
- Alle **Unhealthy** → Security Group lässt Port 80 nicht aus dem Internet zu.
- Mehrere IPs in einem Eintrag → pro IP einen eigenen machen.
- Nur acht IPs → das ist das Maximum pro Antwort.

## Aufräumen
Zuerst die Einträge, dann die Health Checks löschen. Diese kosten laufend.

## Mehr dazu
[Route 53 einfach erklärt](einfach-erklaert.md) · [AWS: Multivalue Answer](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-multivalue.html)
