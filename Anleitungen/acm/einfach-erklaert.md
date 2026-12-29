[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler)

# ACM einfach erklärt

**Dienst:** ACM · **Stichwörter:** acm, certificate manager, zertifikat, https, einfach erklärt, überblick, was nehme ich, welche region, unbekannte aufgabe

## Ziel
Ein Zertifikat ist wie ein Ausweis für deine Webseite. Der Browser prüft ihn und zeigt `https://` ohne Warnung. ACM stellt ihn aus.

## Wörter
| Wort | Heisst |
|---|---|
| Validierung | beweisen, dass die Domain dir gehört |
| CNAME | der DNS-Eintrag als Beweis |
| Pending / Issued | wartet / fertig |
| Wildcard `*` | gilt für viele Namen |
| Importiert | selbst mitgebracht |
| CAA | wer ausstellen darf |

## Was nehme ich?
| In der Aufgabe steht | Nimm |
|---|---|
| HTTPS für eine Domain | [Zertifikat anfordern](zertifikat-anfordern-dns-validierung.md) |
| mehrere Namen, alle Subdomains | [Wildcard](wildcard-zertifikat-mit-mehreren-namen.md) |
| für CloudFront | [in us-east-1](zertifikat-fuer-cloudfront-in-us-east-1.md) |
| für einen Load Balancer | [HTTPS-Listener](../elb/https-listener-mit-acm-und-umleitung.md) |
| für eine API | [API Gateway](zertifikat-in-api-gateway-verwenden.md) |
| DNS nicht bei AWS | [CNAME von Hand](validierung-mit-cname-in-fremdem-dns.md) |
| keine Domain | [selbst machen](aufgaben/eigenes-zertifikat-importieren.md) |
| neues Zertifikat einsetzen | [tauschen](zertifikat-am-alb-tauschen.md) |
| importiertes läuft ab | [neu importieren](importiertes-zertifikat-erneuern.md) |
| Warnung vor Ablauf | [ein Zertifikat](ablauf-ueberwachen-mit-cloudwatch.md), [alle](ablauf-event-mit-eventbridge-melden.md) |
| per Vorlage | [CloudFormation](zertifikat-mit-cloudformation-anlegen.md) |
| direkt auf EC2 | Load Balancer davor, dort das Zertifikat |
| E-Mail als Beweis | [wird eingestellt](validierung-per-email.md) |

## Neue Aufgabe? So gehst du vor
1. Wo kommt das Zertifikat hin? Das bestimmt die Region.
2. Alle Namen aufschreiben. `*.example.com` gilt nicht für `example.com`.
3. Früh anfordern, es kann 30 Minuten dauern.
4. Beim Dienst einsetzen, Port 443 öffnen.

## Prüfen
Status **Issued**. `https://` öffnet ohne Warnung.

## Typische Fehler
- Bleibt auf Pending → [Fehlersuche](fehlersuche-pending-validation.md).
- Fehlt in der Auswahl → falsche Region.
- Löschen geht nicht → [noch in Verwendung](zertifikat-loeschen-trotz-in-use.md).
