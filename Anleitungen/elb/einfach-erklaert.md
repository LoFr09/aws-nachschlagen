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
| Webseite auf mehreren Servern | [Load Balancer für Webseiten erstellen (ALB)](load-balancer-fuer-webseiten-erstellen-alb.md) |
| feste IP, TCP, UDP | [Load Balancer für alles ausser Webseiten (NLB)](load-balancer-fuer-alles-ausser-webseiten-nlb.md) |
| nur intern erreichbar | [Load Balancer nur fürs interne Netz](load-balancer-nur-fuers-interne-netz.md) |
| HTTPS, HTTP umleiten | [HTTPS am Load Balancer einschalten](https-am-load-balancer-einschalten.md) |
| `/api` an andere Server | [Je nach Pfad anderer Server (Pfad-Regel)](je-nach-pfad-anderer-server-pfad-regel.md) |
| mehrere Domains | [Je nach Domain anderer Server (Host-Regel)](je-nach-domain-anderer-server-host-regel.md), [Mehrere Zertifikate am Load Balancer (SNI)](mehrere-zertifikate-am-load-balancer-sni.md) |
| Wartungsseite, Pfad sperren | [Feste Antwort oder Umleitung ohne Server](feste-antwort-oder-umleitung-ohne-server.md) |
| 10 % auf die neue Version | [Neue Version zuerst für wenige (Blue Green)](neue-version-zuerst-fuer-wenige-blue-green.md) |
| Login geht verloren | [Besucher bleibt beim gleichen Server (Sticky Sessions)](besucher-bleibt-beim-gleichen-server-sticky-sessions.md) |
| Code ohne Server | [Funktion hinter dem Load Balancer (Lambda)](funktion-hinter-dem-load-balancer-lambda.md) |
| Anfragen aufzeichnen | [Alle Anfragen aufschreiben (Access Logs)](alle-anfragen-aufschreiben-access-logs.md) |
| Server kommen und gehen | [Mehrere Server hinter einem Load Balancer](../auto-scaling/mehrere-server-hinter-einem-load-balancer.md) |
| Firewall-Geräte dazwischen | Gateway Load Balancer |

## Neue Aufgabe? So gehst du vor
1. Webseite? ALB. Sonst NLB.
2. Von hinten bauen: Server, Target Group, Load Balancer, Regeln.
3. Firewalls: Load Balancer von überall, Server nur vom Load Balancer.

## Prüfen
Target Group → Tab **Targets**: alle `healthy`. Dann den DNS name öffnen.

## Typische Fehler
- Seite lädt endlos → Firewall prüfen.
- `unhealthy` → [Grund nachschlagen](hilfe-server-ist-unhealthy-health-check.md).
- `502`, `503`, `504` → [Fehlersuche](hilfe-load-balancer-meldet-502-503-oder-504.md).
- Anlegen geht nicht → Ein ALB braucht zwei Subnetze in zwei Zonen.

---

**Dienst:** Elastic Load Balancing · **Stichwörter:** elb, load balancer, alb, nlb, einfach erklärt, überblick, welcher load balancer, unbekannte aufgabe
