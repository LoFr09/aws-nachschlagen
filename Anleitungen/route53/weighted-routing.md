[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Weighted Routing: Verkehr nach Prozent aufteilen

**Dienst:** Route 53 · **Stichwörter:** route53, weighted, weighted routing, gewichtet, gewicht, weight, setidentifier, prozent, canary, blue green, neue version testen, lastverteilung dns, invalidchangebatch, change-resource-record-sets

## Ziel
Ein Teil der Benutzer geht auf Server A, der Rest auf Server B. Beispiel: 10 % testen die neue Version.

## Voraussetzungen
Eine [Hosted Zone](hosted-zone-und-a-record.md) (Verzeichnis der Einträge). Ein einfacher A-Eintrag `www` darf noch nicht bestehen, sonst zuerst löschen.

## Schritte in der Konsole
1. Route 53 → **Hosted zones** → `example.com` → **Create record**.
2. Record name `www`, Typ **A**, Value `203.0.113.10`, TTL `60`.
3. Routing policy **Weighted**, Weight `90`, Record ID `server-a`.
4. **Add another record** → `www`, **A**, `203.0.113.20`, TTL `60`.
5. **Weighted**, Weight `10`, Record ID `server-b`.
6. **Create records**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| halb und halb | beide Weight `50` |
| Server B bekommt nichts mehr | Weight `0` |
| Load Balancer als Ziel | **Alias** einschalten statt Value |
| kaputte Server auslassen | pro Eintrag einen [Health Check](health-check-und-failover-routing.md) |

## Prüfen
Zone → **Test record** → `www` → mehrmals **Get response**. Meist kommt `203.0.113.10`, selten `203.0.113.20`.

## Typische Fehler
- Anlegen schlägt fehl → einfacher Eintrag `www` besteht noch.
- Zweiter Eintrag geht nicht → Record ID muss anders heissen.
- Browser zeigt immer denselben Server → er merkt sich die Antwort. Mit **Test record** prüfen.

## Aufräumen
Beide Einträge löschen. Health Checks auch, sie kosten laufend.

## Mehr dazu
[Route 53 einfach erklärt](einfach-erklaert.md) · [AWS: Weighted Routing](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-weighted.html)
