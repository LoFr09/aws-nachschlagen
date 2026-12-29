[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Health Check anlegen und Failover-Routing (Primary/Secondary) einrichten

**Dienst:** Route 53 · **Stichwörter:** route53, health check, failover, failover routing, primary, secondary, active-passive, set identifier, healthcheckid, evaluate target health, dns failover, zweite region, ausfallsicherheit, route53_healthchecks

## Ziel
Ein Health Check fragt regelmässig: «Lebst du noch?» Antwortet der erste Server nicht mehr, schickt Route 53 alle zum zweiten.

## Voraussetzungen
- Eine [Hosted Zone](hosted-zone-und-a-record.md) (Verzeichnis der Einträge). Kein einfacher A-Eintrag `www`.
- Zwei Server mit öffentlicher IP und Port 80 offen. Die IPs unten sind nur Platzhalter, nimm deine echten.

## Schritte in der Konsole
1. Route 53 → **Health checks** → **Create health check** → `firma-primary-hc`, **Endpoint**.
2. IP `203.0.113.10`, **HTTP**, Port `80`, Path `/` → **Create health check**. Warten auf **Healthy**.
3. **Hosted zones** → Zone → **Create record** → `www`, Typ **A**, Value `203.0.113.10`, TTL `60`.
4. Routing policy **Failover**, **Primary**, Health check `firma-primary-hc`, Record ID `primary`.
5. **Add another record** → `www`, **A**, `203.0.113.20`, TTL `60`, **Failover**, **Secondary**, Record ID `secondary`.
6. **Create records**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Load Balancer als Ziel | **Alias** statt Value, **Evaluate target health** **Yes** |
| Prüfseite `/health` | Path in Schritt 2 |

## Prüfen
1. **Test record** → `www` zeigt `203.0.113.10`.
2. Auf dem ersten Server `sudo systemctl stop httpd`. Nach einigen Minuten zeigt **Test record** `203.0.113.20`.
3. Server wieder starten.

## Typische Fehler
- Immer **Unhealthy** → Security Group lässt die Prüfer aus dem Internet nicht auf Port 80, oder die Seite gibt 403 oder 404.
- Private IP → wird nicht geprüft.
- Wechselt nie → Health Check fehlt beim Primary.

## Aufräumen
Zuerst beide Einträge, dann den Health Check löschen. Er kostet laufend.

## Mehr dazu
[Route 53 einfach erklärt](einfach-erklaert.md) · [AWS: Adressen der Prüfer](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/route-53-ip-addresses.html)
