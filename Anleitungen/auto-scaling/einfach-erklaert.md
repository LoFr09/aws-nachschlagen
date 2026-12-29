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
| Webseite, ausfallsicher | [Mehrere Server hinter einem Load Balancer](mehrere-server-hinter-einem-load-balancer.md) |
| immer 2 Server | [Mehrere Server ohne Load Balancer](mehrere-server-ohne-load-balancer.md) |
| «CPU bei 50 % halten» | [Mehr Server bei hoher CPU (Target Tracking)](mehr-server-bei-hoher-cpu-target-tracking.md) |
| «ab 60 % einer, ab 80 % zwei mehr» | [Bei viel Last gleich mehrere Server dazu (Step Scaling)](bei-viel-last-gleich-mehrere-server-dazu-step-scaling.md) |
| Anfragen pro Server | [Mehr Server bei vielen Anfragen](mehr-server-bei-vielen-anfragen.md) |
| viele wartende Aufträge | [Mehr Server bei voller Queue](mehr-server-bei-voller-queue.md) |
| zu festen Uhrzeiten | [Zu festen Zeiten mehr Server](aufgaben/zu-festen-zeiten-mehr-server.md) |
| jede Woche gleiches Muster | Predictive Scaling |
| Webseite abgestürzt | [Kaputte Server automatisch ersetzen (Health Check)](kaputte-server-automatisch-ersetzen-health-check.md) |
| neue Version ausrollen | [Alle Server auf den neuen Stand bringen (Instance Refresh)](alle-server-auf-den-neuen-stand-bringen-instance-refresh.md) |
| Geld sparen | [Geld sparen mit Spot-Servern](geld-sparen-mit-spot-servern.md) |
| Start dauert zu lange | [Server vorbereiten, damit sie schnell starten (Warm Pool)](server-vorbereiten-damit-sie-schnell-starten-warm-pool.md) |
| warten, bis alles installiert ist | [Server erst benutzen, wenn er fertig ist (Lifecycle Hook)](server-erst-benutzen-wenn-er-fertig-ist-lifecycle-hook.md) |
| Mail bei Änderung | [Mail, wenn ein Server dazukommt oder wegfällt](mail-wenn-ein-server-dazukommt-oder-wegfaellt.md) |

## Neue Aufgabe? So gehst du vor
1. Min, Max und Desired aufschreiben.
2. Vorlage bauen, **einen** Server testen.
3. Gruppe in zwei Zonen anlegen, dann die Regel.

## Prüfen
Tab **Instance management**: alle `InService` und `Healthy`.

## Typische Fehler
- Keine Server → [Fehlersuche](hilfe-es-starten-keine-server.md).
- Es werden nicht mehr → Max erhöhen.
- Gelöschte Server kommen wieder → Die Gruppe löschen.

---

**Dienst:** EC2 Auto Scaling · **Stichwörter:** auto scaling, asg, einfach erklärt, überblick, skalieren, welche skalierung, mehr server, unbekannte aufgabe
