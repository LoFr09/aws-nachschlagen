[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Load Balancer einfach erklärt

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
| Webseite auf mehreren Servern | [ALB erstellen](alb-erstellen.md) |
| feste IP, TCP, UDP | [NLB erstellen](nlb-erstellen.md) |
| nur intern erreichbar | [Interner Loadbalancer](interner-loadbalancer.md) |
| HTTPS, HTTP umleiten | [HTTPS](https.md) |
| `/api` an andere Server | [Pfad Regel](pfad-regel.md) |
| mehrere Domains | [Domain Regel](domain-regel.md), [Mehrere Zertifikate](mehrere-zertifikate.md) |
| Wartungsseite, Pfad sperren | [Feste Antwort](feste-antwort.md) |
| 10 % auf die neue Version | [Blue Green](blue-green.md) |
| Login geht verloren | [Sticky Sessions](sticky-sessions.md) |
| Code ohne Server | [Lambda Ziel](lambda-ziel.md) |
| Anfragen aufzeichnen | [Access Logs](access-logs.md) |
| Server kommen und gehen | [Mit Loadbalancer](../auto-scaling/mit-loadbalancer.md) |
| Firewall-Geräte dazwischen | Gateway Load Balancer |

## Neue Aufgabe? So gehst du vor
1. Webseite? ALB. Sonst NLB.
2. Von hinten bauen: Server, Target Group, Load Balancer, Regeln.
3. Firewalls: Load Balancer von überall, Server nur vom Load Balancer.

## Prüfen
Target Group → Tab **Targets**: alle `healthy`. Dann den DNS name öffnen.

## Typische Fehler
- Seite lädt endlos → Firewall prüfen.
- `unhealthy` → [Grund nachschlagen](hilfe-unhealthy.md).
- `502`, `503`, `504` → [Fehlersuche](hilfe-loadbalancer.md).
- Anlegen geht nicht → Ein ALB braucht zwei Subnetze in zwei Zonen.

---

**Dienst:** Elastic Load Balancing · **Stichwörter:** elb, load balancer, alb, nlb, einfach erklärt, überblick, welcher load balancer, unbekannte aufgabe
