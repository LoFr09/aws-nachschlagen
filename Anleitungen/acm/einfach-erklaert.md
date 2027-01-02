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
| HTTPS für eine Domain | [Zertifikat holen](zertifikat-holen.md) |
| mehrere Namen, alle Subdomains | [Wildcard](wildcard.md) |
| für CloudFront | [CloudFront Zertifikat](cloudfront-zertifikat.md) |
| für einen Load Balancer | [HTTPS](../elb/https.md) |
| für eine API | [API Zertifikat](api-zertifikat.md) |
| DNS nicht bei AWS | [Fremdes DNS](fremdes-dns.md) |
| keine Domain | [Ohne Domain](aufgaben/ohne-domain.md) |
| neues Zertifikat einsetzen | [Zertifikat tauschen](zertifikat-tauschen.md) |
| importiertes läuft ab | [Zertifikat erneuern](zertifikat-erneuern.md) |
| Warnung vor Ablauf | [Ablauf Alarm](ablauf-alarm.md), [Ablauf Meldung](ablauf-meldung.md) |
| per Vorlage | [Mit Vorlage](mit-vorlage.md) |
| direkt auf EC2 | Load Balancer davor, dort das Zertifikat |
| E-Mail als Beweis | [Mail Bestätigung](mail-bestaetigung.md) |

## Neue Aufgabe? So gehst du vor
1. Wo kommt das Zertifikat hin? Das bestimmt die Region.
2. Alle Namen aufschreiben. `*.example.com` gilt nicht für `example.com`.
3. Früh anfordern, es kann 30 Minuten dauern.
4. Beim Dienst einsetzen, Port 443 öffnen.

## Prüfen
Status **Issued**. `https://` öffnet ohne Warnung.

## Typische Fehler
- Bleibt auf Pending → [Fehlersuche](hilfe-zertifikat.md).
- Fehlt in der Auswahl → falsche Region.
- Löschen geht nicht → [noch in Verwendung](zertifikat-loeschen.md).

---

**Dienst:** ACM · **Stichwörter:** acm, certificate manager, zertifikat, https, einfach erklärt, überblick, was nehme ich, welche region, unbekannte aufgabe
