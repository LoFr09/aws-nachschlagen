[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# ALB: Anfragen nach Pfad verteilen

**Dienst:** Elastic Load Balancing · **Stichwörter:** path-pattern, pfad regel, path based routing, listener rule, create-rule, priority, url rewrite, /api, PriorityInUse, 404

## Ziel
Eine Adresse, zwei Anwendungen: `/api` geht an andere Server als der Rest.

## Voraussetzungen
- [Load Balancer `web-alb`](alb-mit-target-group-anlegen.md)
- Server `api-1`, der unter `/api/` antwortet. Seine Firewall erlaubt Port 80 von `alb-sg`.

## Schritte in der Konsole
1. EC2 → **Target Groups** (Zielliste) → **Create target group**: **Instances**, `api-tg`, HTTP `80`, `firma-vpc`.
2. **Health check path** (Prüfseite) `/api/` → **Next**.
3. `api-1` markieren → **Include as pending below** → **Create target group**.
4. **Load Balancers** → `web-alb` → Tab **Listeners and rules** → `HTTP:80` anklicken.
5. Tab **Rules** → **Add rule**, Name `api`.
6. **Add condition** → **Path** → `/api` und `/api/*` → **Confirm**.
7. **Forward to target groups** → `api-tg`.
8. **Priority** `10` → **Next** → **Add rule**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nach Name, z. B. `shop.example.com` | [Host-Regel](host-regeln-anlegen.md) |
| alle Bilder | Path `*.jpg` |
| nur für bestimmte IPs | zusätzlich Bedingung **Source IP** |
| Pfad sperren oder umleiten | [Feste Antwort](feste-antwort-und-umleitung.md) |

## Prüfen
`http://DNS-NAME/api/` zeigt die API, `http://DNS-NAME/` die normale Seite.

## Typische Fehler
- `404` unter `/api/` → Die Anwendung bekommt den ganzen Pfad. Auf dem Server einen Ordner `api` anlegen.
- Regel greift nicht → Die kleinere Zahl gewinnt. Priorität ändern. Gross und klein zählt.
- `PriorityInUse` → Andere Zahl nehmen.
- `503` → `api-tg` ist leer.

## Aufräumen
Regel, dann `api-tg` löschen. Server und Load Balancer kosten weiter.

## Mehr dazu
[Load Balancer einfach erklärt](einfach-erklaert.md) · [Übung](aufgaben/zwei-anwendungen-ein-load-balancer.md) · [AWS: Bedingungen](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-condition-types.html) · [AWS: Pfad umschreiben](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-transforms.html)
