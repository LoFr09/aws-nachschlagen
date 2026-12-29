[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# ACM einfach erklärt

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
| HTTPS für eine Domain | [Zertifikat für HTTPS holen](zertifikat-fuer-https-holen.md) |
| mehrere Namen, alle Subdomains | [Ein Zertifikat für viele Namen (Wildcard)](ein-zertifikat-fuer-viele-namen-wildcard.md) |
| für CloudFront | [Zertifikat für CloudFront holen](zertifikat-fuer-cloudfront-holen.md) |
| für einen Load Balancer | [HTTPS am Load Balancer einschalten](../elb/https-am-load-balancer-einschalten.md) |
| für eine API | [Zertifikat bei einer API benutzen](zertifikat-bei-einer-api-benutzen.md) |
| DNS nicht bei AWS | [Zertifikat bestätigen, wenn DNS nicht bei AWS liegt](zertifikat-bestaetigen-wenn-dns-nicht-bei-aws-liegt.md) |
| keine Domain | [HTTPS ohne eigene Domain](aufgaben/https-ohne-eigene-domain.md) |
| neues Zertifikat einsetzen | [Zertifikat am Load Balancer austauschen](zertifikat-am-load-balancer-austauschen.md) |
| importiertes läuft ab | [Selbst hochgeladenes Zertifikat erneuern](selbst-hochgeladenes-zertifikat-erneuern.md) |
| Warnung vor Ablauf | [Alarm, bevor ein bestimmtes Zertifikat abläuft](alarm-bevor-ein-bestimmtes-zertifikat-ablaeuft.md), [Meldung, bevor irgendein Zertifikat abläuft](meldung-bevor-irgendein-zertifikat-ablaeuft.md) |
| per Vorlage | [Zertifikat mit einer Vorlage erstellen (CloudFormation)](zertifikat-mit-einer-vorlage-erstellen-cloudformation.md) |
| direkt auf EC2 | Load Balancer davor, dort das Zertifikat |
| E-Mail als Beweis | [Zertifikat per E-Mail bestätigen](zertifikat-per-e-mail-bestaetigen.md) |

## Neue Aufgabe? So gehst du vor
1. Wo kommt das Zertifikat hin? Das bestimmt die Region.
2. Alle Namen aufschreiben. `*.example.com` gilt nicht für `example.com`.
3. Früh anfordern, es kann 30 Minuten dauern.
4. Beim Dienst einsetzen, Port 443 öffnen.

## Prüfen
Status **Issued**. `https://` öffnet ohne Warnung.

## Typische Fehler
- Bleibt auf Pending → [Fehlersuche](hilfe-zertifikat-wird-nicht-fertig-pending-validation.md).
- Fehlt in der Auswahl → falsche Region.
- Löschen geht nicht → [noch in Verwendung](zertifikat-laesst-sich-nicht-loeschen.md).

---

**Dienst:** ACM · **Stichwörter:** acm, certificate manager, zertifikat, https, einfach erklärt, überblick, was nehme ich, welche region, unbekannte aufgabe
