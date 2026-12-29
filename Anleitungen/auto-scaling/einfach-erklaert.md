[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler)

# Auto Scaling einfach erklärt

**Dienst:** EC2 Auto Scaling · **Stichwörter:** auto scaling, asg, einfach erklärt, überblick, skalieren, welche skalierung, mehr server, unbekannte aufgabe

## Ziel
Wie im Supermarkt: Kommen viele Kunden, gehen mehr Kassen auf. Fällt eine aus, öffnet eine neue.

## Wörter
| Wort | Heisst |
|---|---|
| Launch Template | Vorlage für neue Server |
| Min / Max | nie weniger / nie mehr Server |
| Desired | so viele jetzt |
| Scaling Policy | Regel für mehr oder weniger |
| Health Check | Ist der Server gesund? |

## Was nehme ich?
| In der Aufgabe steht | Nimm |
|---|---|
| Webseite, ausfallsicher | [mit Load Balancer](asg-mit-launch-template-hinter-alb.md) |
| immer 2 Server | [ohne Load Balancer](asg-ohne-load-balancer.md) |
| «CPU bei 50 % halten» | [Target Tracking](target-tracking-cpu.md) |
| «ab 60 % einer, ab 80 % zwei mehr» | [Step Scaling](step-scaling-mit-alarm.md) |
| Anfragen pro Server | [Nach Anfragen](skalierung-nach-anfragen-pro-ziel.md) |
| viele wartende Aufträge | [Nach Queue](skalierung-nach-queue-laenge.md) |
| zu festen Uhrzeiten | [Geplante Aktion](aufgaben/feste-zeiten-skalieren.md) |
| jede Woche gleiches Muster | Predictive Scaling |
| Webseite abgestürzt | [ELB Health Check](elb-health-check-einschalten.md) |
| neue Version ausrollen | [Instance Refresh](instance-refresh.md) |
| Geld sparen | [Spot](mixed-instances-mit-spot.md) |
| Start dauert zu lange | [Warm Pool](warm-pool.md) |
| warten, bis alles installiert ist | [Lifecycle Hook](lifecycle-hook-beim-starten.md) |
| Mail bei Änderung | [Meldung](benachrichtigung-bei-skalierung.md) |

## Neue Aufgabe? So gehst du vor
1. Min, Max und Desired aufschreiben.
2. Vorlage bauen, **einen** Server testen.
3. Gruppe in zwei Zonen anlegen, dann die Regel.

## Prüfen
Tab **Instance management**: alle `InService` und `Healthy`.

## Typische Fehler
- Keine Server → [Fehlersuche](fehlersuche-instanzen-starten-nicht.md).
- Es werden nicht mehr → Max erhöhen.
- Gelöschte Server kommen wieder → Die Gruppe löschen.
