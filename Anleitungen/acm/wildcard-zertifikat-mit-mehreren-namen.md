[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Wildcard-Zertifikat mit mehreren Namen

**Dienst:** ACM · **Stichwörter:** acm, wildcard, stern, *.example.com, san, subject alternative name, mehrere domains, apex, request-certificate, dns validierung, cname, InvalidChangeBatch

## Ziel
Ein Zertifikat (Ausweis für HTTPS) für mehrere Namen. Der Stern `*` steht für jeden Namen auf **einer** Stufe.

| Eintrag | Gilt für | Gilt nicht für |
|---|---|---|
| `example.com` | `example.com` | `www.example.com` |
| `*.example.com` | `www.example.com` | `example.com`, `v1.api.example.com` |
| `*.api.example.com` | `v1.api.example.com` | `api.example.com` |

## Voraussetzungen
Öffentliche Zone `example.com` in Route 53. Region: für CloudFront `us-east-1`, sonst die Region des Load Balancers oder der API.

## Schritte in der Konsole
1. Certificate Manager → **Request a certificate** → öffentliches Zertifikat.
2. **Domain names**: `example.com`.
3. **Add another name to this certificate**: `*.example.com`.
4. Nochmals für `*.api.example.com`.
5. **DNS validation – recommended** → **Request**.
6. Zertifikat öffnen → **Create records in Route 53** → **Create records**.
7. Warten auf **Issued**.

## Prüfen
Zertifikat öffnen: Status **Issued**, bei **Domains** stehen alle Namen mit **Success**.

## Typische Fehler
- Browser warnt bei `example.com` → nur der Stern ist drin. Beide Namen nehmen.
- Name vergessen → ergänzen geht nicht. Neu anfordern und [tauschen](zertifikat-am-alb-tauschen.md).
- Weniger DNS-Einträge als Namen → richtig so. `example.com` und `*.example.com` teilen sich einen.
- Nur der Stern scheitert → [CAA-Eintrag](caa-eintrag-pruefen-und-setzen.md) mit `issuewild` prüfen.

## Aufräumen
Zertifikat vom Dienst lösen, dann **Delete**. DNS-Einträge nur löschen, wenn kein anderes Zertifikat sie braucht.

## Mehr dazu
[ACM einfach erklärt](einfach-erklaert.md) · [Policy: Route 53](../../Policy/route53/route53-eintraege-aendern.md) · AWS: [Eigenschaften](https://docs.aws.amazon.com/acm/latest/userguide/acm-certificate-characteristics.html), [DNS validation](https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html)
