[Startseite](../../../README.md) · [Elastic Load Balancing](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Zwei Anwendungen hinter einem Load Balancer (nach Pfad)

**Dienst:** Elastic Load Balancing · **Stichwörter:** pfadbasiert, path based routing, listener rule, listener-regel, /api/*, zwei target groups, priorität, fixed response, host header

## Aufgabe
Unter einer Adresse laufen zwei Anwendungen. `/api/...` geht an die Gruppe `api`, alles andere an die Gruppe `web`.

## Lösung

<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

1. **Zwei Target Groups** (Listen der Ziele): `web` und `api`, je mit eigenem Health Check (Prüfseite).
2. **Application Load Balancer** mit Listener (Eingang) HTTP 80, **Standardaktion** an `web`.
3. Listener öffnen → **Regel hinzufügen**.
4. Bedingung **Pfad**: `/api` und `/api/*`.
5. Weiterleiten an `api`.
6. Priorität `10` → speichern.

Gut zu wissen:
- Die kleinere Zahl wird zuerst geprüft, die Standardaktion zuletzt.
- `/api/*` gilt **nicht** für `/api`. Darum beide eintragen.
- Die Anwendung bekommt den ganzen Pfad, also `/api/test`, nicht `/test`.

Alle Klicks: [Nach Pfad verteilen](../pfad-regeln-anlegen.md)

</details>

## Prüfen
1. `http://DNS-NAME-DES-LB/` zeigt die Antwort von `web`.
2. `http://DNS-NAME-DES-LB/api/test` zeigt die Antwort von `api`.

## Wenn es nicht geht
- `404` unter `/api` → Auf dem Webserver den Ordner `/var/www/html/api/` anlegen.
- Alles landet bei `web` → Muster oder Priorität prüfen.
- `503` nur unter `/api` → Die Gruppe `api` ist leer.

## Aufräumen
Regel, Load Balancer (kostet), Target Groups, Server.

## Mehr dazu
[Load Balancer einfach erklärt](../einfach-erklaert.md) · [Nach Name verteilen](../host-regeln-anlegen.md) · [AWS: Bedingungen](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-condition-types.html)
