[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Zertifikat anfordern und per DNS über Route 53 validieren

**Dienst:** ACM · **Stichwörter:** acm, certificate manager, zertifikat, certificate, tls, ssl, https, dns validierung, dns validation, cname, route 53, us-east-1, pending validation, issued

## Ziel
Ein Zertifikat ist der Ausweis deiner Webseite. Damit geht `https://` ohne Warnung. Du beweist mit einem DNS-Eintrag, dass die Domain dir gehört.

## Voraussetzungen
Öffentliche Zone (DNS-Liste der Domain) `example.com` in Route 53.

## Schritte in der Konsole
1. Oben rechts die Region wählen:
   - für CloudFront **immer** `us-east-1` (N. Virginia)
   - für Load Balancer oder API Gateway dieselbe Region wie dort
2. Certificate Manager → **Request a certificate** → öffentliches Zertifikat (public).
3. **Domain names**: `shop.example.com`.
4. «Enable export» nicht anhaken. **DNS validation – recommended** → **Request**.
5. Zertifikat öffnen → **Create records in Route 53** → **Create records**.
6. Warten auf **Issued** (ausgestellt). Bis zu 30 Minuten sind normal.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| mehrere Namen oder `*` | [Wildcard-Zertifikat](wildcard-zertifikat-mit-mehreren-namen.md) |
| DNS bei anderem Anbieter | [CNAME von Hand](validierung-mit-cname-in-fremdem-dns.md) |
| keine Domain vorhanden | [selbst machen](aufgaben/eigenes-zertifikat-importieren.md) |

## Prüfen
Status ist **Issued**, bei **Domains** steht **Success**.

## Typische Fehler
- Bleibt auf Pending validation → [Fehlersuche](fehlersuche-pending-validation.md).
- Fehlt in der Auswahl → falsche Region. Dort neu anfordern.
- «Create records in Route 53» fehlt → Zone liegt nicht hier, Rechte fehlen, oder der Name ist schon bestätigt.
- Failed oder timed out → löschen, DNS-Eintrag korrigieren, neu anfordern.

## Aufräumen
Zertifikat zuerst vom Load Balancer oder von CloudFront lösen, dann **Delete**. Den CNAME (DNS-Eintrag) nur löschen, wenn kein anderes Zertifikat ihn braucht. Ohne ihn wird nicht erneuert.

## Mehr dazu
[ACM einfach erklärt](einfach-erklaert.md) · [Policy: Zertifikat](../../Policy/acm/acm-zertifikat.md) · [Policy: Route 53](../../Policy/route53/route53-eintraege-aendern.md) · [AWS: Zertifikat anfordern](https://docs.aws.amazon.com/acm/latest/userguide/acm-public-certificates.html)
