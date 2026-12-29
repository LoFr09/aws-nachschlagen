[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Zertifikat für CloudFront in us-east-1

**Dienst:** ACM, CloudFront · **Stichwörter:** acm, cloudfront, us-east-1, n. virginia, zertifikat fehlt in auswahl, falsche region, viewer certificate, custom ssl certificate, InvalidViewerCertificate, zweite region

## Ziel
CloudFront nimmt nur Zertifikate (Ausweis für HTTPS) aus **us-east-1**. Liegt deines in einer anderen Region, forderst du dort ein zweites an.

## Voraussetzungen
- [Distribution](../cloudfront/distribution-vor-privatem-s3-mit-oac.md).
- Öffentliche Zone `example.com` in Route 53.

## Schritte in der Konsole
1. Oben rechts **US East (N. Virginia)** wählen.
2. Certificate Manager → **Request a certificate** → `shop.example.com` → **DNS validation – recommended** → **Request**.
3. Zertifikat öffnen. Bei Pending validation: **Create records in Route 53** → **Create records**.
4. Warten auf **Issued**.
5. CloudFront → Distribution → Tab **General** → **Add a domain** → `shop.example.com` → **Next**.
6. Zertifikat wählen → **Next** → **Add domains**.
7. In Route 53 den Namen auf CloudFront zeigen lassen: [Schritte 5 bis 8](../cloudfront/eigene-domain-mit-acm-zertifikat.md).

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Region |
|---|---|
| CloudFront | `us-east-1` |
| API Gateway edge-optimized | `us-east-1` |
| API Gateway regional | wie die API |
| Load Balancer | wie der Load Balancer |

## Prüfen
`https://shop.example.com` öffnen: keine Warnung.

## Typische Fehler
- Zertifikat fehlt in der Auswahl → falsche Region oder nicht **Issued**.
- `InvalidViewerCertificate` → falsche Region, oder der Name steht nicht im Zertifikat.
- **Create records** fehlt → der DNS-Eintrag ist schon da. Er gilt für alle Regionen.

## Aufräumen
Domain bei CloudFront entfernen, dann das Zertifikat löschen. Den CNAME (DNS-Eintrag) stehen lassen, solange das andere Zertifikat lebt.

## Mehr dazu
[ACM einfach erklärt](einfach-erklaert.md) · [Policy: Zertifikat](../../Policy/acm/acm-zertifikat.md) · [AWS: DNS validation](https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html)
