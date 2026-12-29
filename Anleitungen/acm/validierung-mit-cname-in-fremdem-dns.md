[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Zertifikat validieren, wenn das DNS nicht bei Route 53 liegt

**Dienst:** ACM · **Stichwörter:** acm, cname, fremder dns, externer provider, registrar, godaddy, infomaniak, cloudflare, dns validierung, export to csv, doppelter domainname, unterstrich, pending validation

## Ziel
Die Domain liegt nicht in Route 53. Du trägst den Beweis für das Zertifikat beim Anbieter von Hand ein.

## Voraussetzungen
Zugang zum DNS beim Anbieter. Region: für CloudFront `us-east-1`, sonst die Region des Load Balancers oder der API.

## Schritte in der Konsole
1. Certificate Manager → **Request a certificate** → öffentliches Zertifikat.
2. `shop.example.com` → **DNS validation – recommended** → **Request**.
3. Zertifikat öffnen → **Domains** → **CNAME name** und **CNAME value** kopieren.
4. Beim Anbieter neuen Eintrag anlegen, Typ **CNAME** (Name zeigt auf Name).
5. Name und Wert eintragen → speichern.
6. Warten auf **Issued**.

| Feld | Anbieter will alles | Anbieter hängt die Domain selbst an |
|---|---|---|
| Name | `_a1b2c3.shop.example.com.` | `_a1b2c3.shop` |
| Wert | `_d4e5f6.acm-validations.aws.` | `_d4e5f6.acm-validations.aws.` |

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| viele Namen | **Export to CSV**, pro Zeile ein Eintrag |
| Zone in anderem AWS-Konto | gleich, Eintrag dort in Route 53 anlegen |

## Prüfen
Status ist **Issued**.

## Typische Fehler
- Bleibt auf Pending → Domain steht doppelt im Namen. Nur den vorderen Teil eintragen.
- Wert wird abgelehnt → Punkt am Ende weglassen, sonst auch den Unterstrich im **Wert**. Im **Namen** muss er bleiben.
- Eintrag stimmt, trotzdem Pending → [CAA-Eintrag](caa-eintrag-pruefen-und-setzen.md) prüfen.
- Timed out → nach 72 Stunden löschen und neu anfordern.

## Aufräumen
Zertifikat löschen, dann den CNAME. Bleibt das Zertifikat, muss der CNAME bleiben, sonst wird es nicht erneuert.

## Mehr dazu
[ACM einfach erklärt](einfach-erklaert.md) · [Fehlersuche](fehlersuche-pending-validation.md) · AWS: [DNS validation](https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html), [Probleme](https://docs.aws.amazon.com/acm/latest/userguide/troubleshooting-DNS-validation.html)
