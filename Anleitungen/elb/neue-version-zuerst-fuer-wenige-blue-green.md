[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Neue Version zuerst für wenige (Blue Green)

## Ziel
Die neue Version bekommt zuerst nur 10 % der Besucher. Klappt es, schaltest du ganz um.

## Voraussetzungen
- [Load Balancer `web-alb`](load-balancer-fuer-webseiten-erstellen-alb.md), zeigt auf `web-tg` (alte Version)
- Server `web-green` mit neuer Version, Firewall erlaubt Port 80 von `alb-sg`

## Schritte in der Konsole
1. EC2 → **Target Groups** (Zielliste) → **Create target group**: **Instances**, `green-tg`, HTTP `80`, `firma-vpc` → **Next**.
2. `web-green` markieren → **Include as pending below** → **Create target group**.
3. **Load Balancers** → `web-alb` → **Listeners and rules** → `HTTP:80` anklicken.
4. Tab **Rules** → Regel **Default** markieren → **Actions** → **Edit rule**.
5. **Forward to target groups:** `web-tg` Gewicht `100`, **Add target group** → `green-tg` Gewicht `0` → **Save changes**.
6. `green-tg` → Tab **Targets**: warten, bis `healthy`.
7. Regel nochmals öffnen: Gewichte `90` und `10`.
8. Alles gut: `0` und `100`. Fehler: zurück auf `100` und `0`.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Besucher bleibt bei einer Version | in der Regel **Target group stickiness** einschalten |
| zwei Load Balancer | [Weighted Routing](../route53/besucher-nach-prozent-aufteilen-weighted.md) |
| nur Server austauschen | [Instance Refresh](../auto-scaling/alle-server-auf-den-neuen-stand-bringen-instance-refresh.md) |

## Prüfen
Seite etwa 20-mal laden: Ein paarmal kommt die neue Version, nach dem Umschalten immer.

## Typische Fehler
- Manchmal `502` oder `503` → `green-tg` ist nicht gesund. Gewicht auf `0`.
- Fehler beim Speichern → Bei [Sticky Sessions](besucher-bleibt-beim-gleichen-server-sticky-sessions.md) auch in der Regel Stickiness einschalten.
- Gewicht wirkt nicht → Eine andere Regel greift vorher.

## Aufräumen
Regel auf eine Gruppe stellen, dann die andere samt Servern löschen (kosten).

## Mehr dazu
[Load Balancer einfach erklärt](einfach-erklaert.md) · [AWS: Gewichtete Gruppen](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-action-types.html)

---

**Dienst:** Elastic Load Balancing · **Stichwörter:** blue green deployment, canary, weighted target groups, gewichtung, forward config, neue version ausrollen, rollback, modify-listener, AWSALBTG, Blue/Green
