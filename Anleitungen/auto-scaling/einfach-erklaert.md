[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Auto Scaling einfach erklärt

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
| Webseite, ausfallsicher | [Mit Loadbalancer](mit-loadbalancer.md) |
| immer 2 Server | [Ohne Loadbalancer](ohne-loadbalancer.md) |
| «CPU bei 50 % halten» | [CPU Skalierung](cpu-skalierung.md) |
| «ab 60 % einer, ab 80 % zwei mehr» | [Step Scaling](step-scaling.md) |
| Anfragen pro Server | [Anfragen Skalierung](anfragen-skalierung.md) |
| viele wartende Aufträge | [Queue Skalierung](queue-skalierung.md) |
| zu festen Uhrzeiten | [Feste Zeiten](aufgaben/feste-zeiten.md) |
| jede Woche gleiches Muster | Predictive Scaling |
| Webseite abgestürzt | [Health Check](health-check.md) |
| neue Version ausrollen | [Server erneuern](server-erneuern.md) |
| Geld sparen | [Spot Server](spot-server.md) |
| Start dauert zu lange | [Warm Pool](warm-pool.md) |
| warten, bis alles installiert ist | [Lifecycle Hook](lifecycle-hook.md) |
| Mail bei Änderung | [Server Mail](server-mail.md) |

## Neue Aufgabe? So gehst du vor
1. Min, Max und Desired aufschreiben.
2. Vorlage bauen, **einen** Server testen.
3. Gruppe in zwei Zonen anlegen, dann die Regel.

## Prüfen
Tab **Instance management**: alle `InService` und `Healthy`.

## Typische Fehler
- Keine Server → [Fehlersuche](hilfe-server.md).
- Es werden nicht mehr → Max erhöhen.
- Gelöschte Server kommen wieder → Die Gruppe löschen.

---

**Dienst:** EC2 Auto Scaling · **Stichwörter:** auto scaling, asg, einfach erklärt, überblick, skalieren, welche skalierung, mehr server, unbekannte aufgabe
