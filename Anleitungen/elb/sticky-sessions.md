[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Sticky Sessions beim ALB einschalten

**Dienst:** Elastic Load Balancing · **Stichwörter:** sticky sessions, session affinity, stickiness, cookie, AWSALB, lb_cookie, app_cookie, login verloren, warenkorb weg, modify-target-group-attributes

## Ziel
Ein Besucher landet immer auf demselben Server. Nötig, wenn Login oder Warenkorb nur auf diesem Server gespeichert sind.

## Voraussetzungen
[Load Balancer](alb-mit-target-group-anlegen.md) mit Target Group (Liste der Ziele) `web-tg` und mindestens 2 gesunden Servern.

## Schritte in der Konsole
1. EC2 → **Target Groups** → `web-tg` → Tab **Attributes** → **Edit**.
2. **Turn on stickiness** einschalten.
3. **Stickiness type:** **Load balancer generated cookie** (Merkzettel im Browser).
4. **Stickiness duration:** `1` hour → **Save changes**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| «für 1 Tag» | Dauer 24 Stunden |
| Cookie der Anwendung, z. B. `PHPSESSID` | **Application-based cookie** und den Namen eintragen |
| Login soll auch einen Serverausfall überleben | Daten auslagern: [DynamoDB](../dynamodb/README.md) oder ElastiCache |
| Besucher soll bei einer Version bleiben | [Blue/Green](gewichtete-target-groups-blue-green.md) |

## Prüfen
1. Seite im Browser mehrmals neu laden: Es bleibt derselbe Server.
2. Entwicklertools (F12) → Cookies: `AWSALB` ist da.

## Typische Fehler
- Login trotzdem weg → Der Server wurde ersetzt.
- Ein Server hat viel mehr zu tun → Dauer kürzer machen.
- `AWSALB` fehlt → Falsche Target Group geändert.
- Eigenes Cookie wirkt nicht → Name muss genau gleich geschrieben sein.

## Aufräumen
Stickiness wieder ausschalten. Load Balancer und Server kosten weiter.

## Mehr dazu
[Load Balancer einfach erklärt](einfach-erklaert.md) · [AWS: Sticky Sessions](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html)
