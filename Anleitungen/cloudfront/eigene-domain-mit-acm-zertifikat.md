[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Eigene Domain mit ACM-Zertifikat an die Distribution hängen

**Dienst:** CloudFront · **Stichwörter:** cloudfront, eigene domain, custom domain, alternate domain name, cname, alias, acm, zertifikat, us-east-1, sni-only, route 53, alias record, a record, aaaa, Z2FDTNDATAQYW2, https

## Ziel
Deine Seite öffnet unter `https://shop.example.com` statt unter `dxxxx.cloudfront.net`.

## Voraussetzungen
- [Distribution](distribution-vor-privatem-s3-mit-oac.md).
- [Zertifikat](../acm/zertifikat-anfordern-dns-validierung.md) (Ausweis für HTTPS) für `shop.example.com`, Status **Issued**, in **us-east-1**. Andere Regionen gehen nicht.
- Öffentliche Zone `example.com` in Route 53.

## Schritte in der Konsole
1. CloudFront → Distribution → Tab **General** → **Add a domain**.
2. `shop.example.com` → **Next**.
3. Zertifikat wählen → **Next** → **Add domains**.
4. Warten, bis **Deployed** steht.
5. Route 53 → **Hosted zones** → `example.com` → **Create record**.
6. Record name `shop`, Typ **A**, **Alias** (Verweis auf AWS-Dienst) einschalten.
7. **Alias to CloudFront distribution** → deine Distribution → **Create records**.
8. Ist IPv6 an: dasselbe nochmals mit Typ **AAAA**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Domain ohne `shop` | Record name leer lassen |
| mehrere Namen | alle bei CloudFront eintragen, das [Zertifikat](../acm/wildcard-zertifikat-mit-mehreren-namen.md) muss alle enthalten |
| DNS bei anderem Anbieter | dort CNAME `shop` auf `dxxxx.cloudfront.net` |

## Prüfen
`https://shop.example.com` zeigt die Seite ohne Warnung.

## Typische Fehler
- Zertifikat fehlt in der Auswahl → falsche Region oder noch nicht **Issued**.
- Name abgelehnt → er steht nicht im Zertifikat.
- Distribution fehlt bei Route 53 → zuerst Schritte 1 bis 4.
- Seite nicht gefunden → Eintrag fehlt oder steht in der falschen Zone.

## Aufräumen
Einträge in Route 53 löschen. Dann bei CloudFront unter **General** → **Edit** Domain und Zertifikat entfernen, zuletzt das Zertifikat löschen.

## Mehr dazu
[CloudFront einfach erklärt](einfach-erklaert.md) · [Policy: Zertifikat](../../Policy/acm/acm-zertifikat.md) · [Policy: Route 53](../../Policy/route53/route53-eintraege-aendern.md) · [AWS: Eigene Domain](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/CNAMEs.html)
