[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Geolocation Routing: Antwort nach Land oder Kontinent

**Dienst:** Route 53 · **Stichwörter:** route53, geolocation, geo routing, land, kontinent, countrycode, continentcode, default record, schweiz, ch, eu, sprache, test-dns-answer, edns0, noerror ohne antwort

## Ziel
Benutzer bekommen je nach Land eine andere Adresse. Beispiel: Schweiz, übriges Europa, alle anderen.

## Voraussetzungen
Eine [Hosted Zone](hosted-zone-und-a-record.md) (Verzeichnis der Einträge). Ein einfacher A-Eintrag `www` darf noch nicht bestehen.

## Schritte in der Konsole
1. Route 53 → **Hosted zones** → `example.com` → **Create record**.
2. Record name `www`, Typ **A**, Value `203.0.113.10`, TTL `60`.
3. Routing policy **Geolocation**, Location **Switzerland**, Record ID `schweiz`.
4. **Add another record** → gleicher Name, `203.0.113.20`, **Europe**, Record ID `europa`.
5. **Add another record** → gleicher Name, `203.0.113.30`, **Default**, Record ID `default`.
6. **Create records**.

Das kleinere Gebiet gewinnt: Schweiz vor Europa.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| anderes Land oder anderer Kontinent | **Location** |
| Ziel ist ein Load Balancer | **Alias** einschalten statt Value |
| schnellste Region | [Latency Routing](latency-routing.md) |
| Land ganz sperren | [CloudFront](../cloudfront/laender-sperren.md), DNS sperrt nicht sicher |

## Prüfen
1. Zone → **Test record** → `www`, Typ **A**.
2. Bei **EDNS0 client subnet IP** eine öffentliche IP aus der Schweiz eingeben, z. B. deine eigene → **Get response**.

Erwartet: `203.0.113.10`. Ohne IP fragt das Werkzeug aus den USA, dann kommt `203.0.113.30`.

## Typische Fehler
- Manche bekommen keine Antwort → **Default** fehlt.
- Anlegen schlägt fehl → einfacher Eintrag `www` besteht noch, oder zweimal dasselbe Land.
- Falsches Land → Benutzer hat ein VPN oder einen DNS-Server im Ausland.

## Aufräumen
Alle drei Einträge löschen.

## Mehr dazu
[Route 53 einfach erklärt](einfach-erklaert.md) · [AWS: Geolocation Routing](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-geo.html)
