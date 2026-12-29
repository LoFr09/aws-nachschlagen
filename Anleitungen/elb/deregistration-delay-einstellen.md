[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Deregistration Delay einstellen (Connection Draining)

**Dienst:** Elastic Load Balancing · **Stichwörter:** deregistration delay, connection draining, draining, ziel entfernen dauert, deployment langsam, 300 sekunden, deregistration_delay.timeout_seconds, unused

## Ziel
Nimmst du einen Server weg, wartet der Load Balancer noch auf laufende Anfragen. Normal sind das 300 Sekunden. Mit 30 geht es schneller.

## Voraussetzungen
- [Target Group `web-tg`](alb-mit-target-group-anlegen.md) (Liste der Ziele) mit 2 Servern
- Keine Anfrage dauert länger als 30 Sekunden, auch kein Upload

## Schritte in der Konsole
1. EC2 → **Target Groups** → `web-tg` → Tab **Attributes** → **Edit**.
2. **Deregistration delay** auf `30` seconds.
3. **Save changes**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| lange Uploads, 10 Minuten | `600`, erlaubt sind 0 bis 3600 |
| sofort entfernen | `0`. Laufende Anfragen brechen ab. |
| neue Server langsam belasten | gleicher Ort: **Slow start duration** |

## Prüfen
Nur bei Servern, die **nicht** zu einer Auto Scaling Group gehören:
1. Tab **Targets** → einen Server markieren → **Deregister**.
2. Es steht `draining`, nach etwa 30 Sekunden ist er weg.
3. Mit **Register targets** wieder eintragen.

## Typische Fehler
- `502` beim Austauschen von Servern → Wert ist zu klein, erhöhen.
- Entfernen dauert 5 Minuten → Wert steht noch auf `300`.
- Einstellung fehlt → Bei Target Groups für Lambda gibt es sie nicht.

## Aufräumen
Wert zurück auf `300`. Server und Load Balancer kosten weiter.

## Mehr dazu
[Load Balancer einfach erklärt](einfach-erklaert.md) · [Instance Refresh](../auto-scaling/instance-refresh.md) · [AWS: Attribute der Target Group](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html)
