[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler)

# Load Balancer einfach erklärt

**Dienst:** Elastic Load Balancing · **Stichwörter:** elb, load balancer, alb, nlb, einfach erklärt, überblick, welcher load balancer, unbekannte aufgabe

## Ziel
Wie der Empfang in einem Büro: Alle kommen zur gleichen Tür und werden auf die Mitarbeiter verteilt.

## Wörter
| Wort | Heisst |
|---|---|
| ALB | für Webseiten, liest Namen und Pfad |
| NLB | für TCP und UDP, kann feste IPs |
| Listener | der Eingang, z. B. Port 80 |
| Target Group | Liste der Server dahinter |
| Health Check | Prüfung, ob ein Server antwortet |

## Was nehme ich?
| In der Aufgabe steht | Nimm |
|---|---|
| Webseite auf mehreren Servern | [ALB](alb-mit-target-group-anlegen.md) |
| feste IP, TCP, UDP | [NLB](network-load-balancer-tcp.md) |
| nur intern erreichbar | [Interner ALB](interner-load-balancer.md) |
| HTTPS, HTTP umleiten | [HTTPS-Listener](https-listener-mit-acm-und-umleitung.md) |
| `/api` an andere Server | [Pfad-Regel](pfad-regeln-anlegen.md) |
| mehrere Domains | [Host-Regel](host-regeln-anlegen.md), [Zertifikate](mehrere-zertifikate-mit-sni.md) |
| Wartungsseite, Pfad sperren | [Feste Antwort](feste-antwort-und-umleitung.md) |
| 10 % auf die neue Version | [Gewichte](gewichtete-target-groups-blue-green.md) |
| Login geht verloren | [Sticky Sessions](sticky-sessions.md) |
| Code ohne Server | [Lambda als Ziel](lambda-als-ziel.md) |
| Anfragen aufzeichnen | [Access Logs](access-logs-nach-s3.md) |
| Server kommen und gehen | [Auto Scaling](../auto-scaling/asg-mit-launch-template-hinter-alb.md) |
| Firewall-Geräte dazwischen | Gateway Load Balancer |

## Neue Aufgabe? So gehst du vor
1. Webseite? ALB. Sonst NLB.
2. Von hinten bauen: Server, Target Group, Load Balancer, Regeln.
3. Firewalls: Load Balancer von überall, Server nur vom Load Balancer.

## Prüfen
Target Group → Tab **Targets**: alle `healthy`. Dann den DNS name öffnen.

## Typische Fehler
- Seite lädt endlos → Firewall prüfen.
- `unhealthy` → [Grund nachschlagen](health-check-einstellen-und-fehler-finden.md).
- `502`, `503`, `504` → [Fehlersuche](fehlersuche-502-503-504.md).
- Anlegen geht nicht → Ein ALB braucht zwei Subnetze in zwei Zonen.
