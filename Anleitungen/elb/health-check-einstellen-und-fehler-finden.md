[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Health Check der Target Group einstellen und unhealthy Ziele finden

**Dienst:** Elastic Load Balancing · **Stichwörter:** health check, unhealthy, healthy, target health, describe-target-health, matcher, 403, 502, 503, timeout, reason code, health check path, target.timeout, responsecodemismatch

## Ziel
Der Load Balancer ruft bei jedem Server (Ziel) regelmässig eine Seite auf. Klappt das nicht, ist das Ziel `unhealthy` und bekommt keine Besucher.

## Voraussetzungen
[Target Group `web-tg`](alb-mit-target-group-anlegen.md) (Liste der Ziele).

## Schritte in der Konsole
**Ansehen:** EC2 → **Target Groups** → `web-tg` → Tab **Targets** → **Health status details** lesen.

**Einstellen:**
1. Tab **Health checks** → **Edit**.
2. **Health check path:** `/` oder die Seite aus der Aufgabe.
3. **Advanced health check settings** → **Success codes** `200` → **Save changes**.

| Grund | Beheben |
|---|---|
| `Target.Timeout` | Firewall: `web-sg` muss den Port von `alb-sg` erlauben |
| `Target.ResponseCodeMismatch` 403 | `index.html` fehlt |
| `Target.ResponseCodeMismatch` 404 | Pfad gibt es nicht |
| `Target.FailedHealthChecks` | Webserver läuft nicht oder auf anderem Port |
| `Target.NotInUse` | kein Listener leitet hierher, oder Zone fehlt beim ALB |
| `Target.InvalidState` | Server ist gestoppt oder beendet |
| `Elb.InitialHealthChecking` | warten |

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| alle 10 Sekunden prüfen | **Interval** `10` |
| nach 2 Fehlern krank | **Unhealthy threshold** `2` |
| Weiterleitung ist in Ordnung | **Success codes** `200-399` |

## Prüfen
Tab **Targets**: Alle Ziele sind `healthy`.

## Typische Fehler
- Kurz nach dem Start `unhealthy` → Warten, Startskript läuft noch.
- Grund unklar → Auf dem Server `curl -i http://localhost/` eingeben. Kommt `200`, ist die Firewall schuld.

## Aufräumen
Nichts angelegt. Der Load Balancer kostet weiter.

## Mehr dazu
[Load Balancer einfach erklärt](einfach-erklaert.md) · [AWS: Health Checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)
