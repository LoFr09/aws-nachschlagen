[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# ALB: feste Antwort und Umleitung ohne Server

**Dienst:** Elastic Load Balancing · **Stichwörter:** fixed-response, feste antwort, wartungsseite, 503, redirect, umleitung, 301, 302, pfad sperren, 403, listener rule

## Ziel
Der Load Balancer antwortet selbst, ohne Server. Hier sperrt er `/admin` und leitet `/alt/` nach `/neu/` um.

## Voraussetzungen
[Load Balancer `web-alb`](alb-mit-target-group-anlegen.md) mit Listener (Eingang) auf Port 80.

## Schritte in der Konsole
**Sperren:**
1. EC2 → **Load Balancers** → `web-alb` → **Listeners and rules** → `HTTP:80` anklicken.
2. **Add rule**, Name `admin-sperren`.
3. **Add condition** → **Path** → `/admin` und `/admin/*` → **Confirm**.
4. **Return fixed response:** Code `403`, Typ `text/plain`, Text `Kein Zugriff`.
5. **Priority** `5` → **Next** → **Add rule**.

**Umleiten:**
1. **Add rule**, Name `alt-nach-neu`, Path `/alt/*`.
2. **Redirect to URL** → Path `/neu/`, Status **301**.
3. **Priority** `6` → **Next** → **Add rule**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Wartungsseite für alles | Path `/*`, Code `503`, Priority `1`. Danach löschen. |
| nur vorübergehend umleiten | Status **302** |
| auf andere Domain | bei Redirect den Host ändern |
| HTTP auf HTTPS | [HTTPS-Anleitung](https-listener-mit-acm-und-umleitung.md) |

## Prüfen
1. `http://DNS-NAME/admin` zeigt `Kein Zugriff`.
2. `http://DNS-NAME/alt/seite` springt auf `/neu/`.

## Typische Fehler
- «Zu viele Weiterleitungen» → Das Ziel trifft dieselbe Regel. Path enger machen.
- Alte Umleitung bleibt im Browser → 301 wird gespeichert. Privates Fenster nehmen.
- Regel greift nicht → Die kleinere Zahl gewinnt. Priorität prüfen.
- Umlaute falsch → Text ohne Umlaute schreiben.

## Aufräumen
Beide Regeln löschen. Der Load Balancer kostet weiter.

## Mehr dazu
[Load Balancer einfach erklärt](einfach-erklaert.md) · [AWS: Aktionen für Regeln](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-action-types.html)
