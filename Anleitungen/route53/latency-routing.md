[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Latency Routing: Benutzer zur schnellsten Region

**Dienst:** Route 53 · **Stichwörter:** route53, latency, latency routing, latenz, region, schnellste region, multi region, setidentifier, zwei regionen, alb, alias, evaluatetargethealth, invalidchangebatch

## Ziel
Deine Anwendung läuft in zwei Regionen (AWS-Standorten). Jeder Benutzer kommt automatisch zur schnelleren.

## Voraussetzungen
- Eine [Hosted Zone](hosted-zone-und-a-record.md) (Verzeichnis der Einträge). Kein einfacher A-Eintrag `www`.
- Je ein [Load Balancer](../elb/alb-mit-target-group-anlegen.md) in `eu-central-1` und `us-east-1`.

## Schritte in der Konsole
1. Route 53 → **Hosted zones** → `example.com` → **Create record**.
2. Record name `www`, Typ **A**, **Alias** einschalten.
3. **Alias to Application and Classic Load Balancer** → `eu-central-1` → Load Balancer wählen.
4. Routing policy **Latency**, Region `eu-central-1`, **Evaluate target health** an, Record ID `frankfurt`.
5. **Add another record** → dasselbe mit `us-east-1`, Record ID `virginia`.
6. **Create records**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Server statt Load Balancer | ohne **Alias**, IP bei Value, TTL `60` |
| dritte Region | ein Eintrag mehr, pro Region nur einer |
| nach Land statt Tempo | [Geolocation](geolocation-routing.md) |

## Prüfen
1. Zone → **Test record** → `www`, Typ **A** → **Get response**. Ohne IP fragt das Werkzeug aus `us-east-1`: Es kommt der Load Balancer dort.
2. Nochmals mit deiner eigenen IP bei **EDNS0 client subnet IP**. Aus der Schweiz kommt normalerweise Frankfurt.

## Typische Fehler
- Anlegen schlägt fehl → einfacher Eintrag `www` besteht noch, oder zweimal dieselbe Region.
- Falsche Region → bei **Region** steht nicht die Region des Load Balancers.
- Ausgefallene Region bekommt Verkehr → **Evaluate target health** ist aus.

## Aufräumen
Beide Einträge löschen, dann die Load Balancer in **beiden** Regionen. Sie kosten laufend.

## Mehr dazu
[Route 53 einfach erklärt](einfach-erklaert.md) · [AWS: Latency Routing](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-latency.html)
