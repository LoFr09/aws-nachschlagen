[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Mehrere Zertifikate auf einem HTTPS-Listener (SNI)

**Dienst:** Elastic Load Balancing · **Stichwörter:** sni, mehrere zertifikate, mehrere domains, https, acm, add-listener-certificates, zertifikatswarnung, NET::ERR_CERT_COMMON_NAME_INVALID, server name indication

## Ziel
Zwei Domains mit HTTPS hinter einem Load Balancer. Er wählt das Zertifikat (Ausweis der Webseite) selbst nach dem Namen. Das heisst SNI.

## Voraussetzungen
- [Load Balancer mit HTTPS](https-listener-mit-acm-und-umleitung.md) für `www.example.com`
- [Zweites Zertifikat](../acm/zertifikat-anfordern-dns-validierung.md) für `shop.example.com`, Status **Issued**, **gleiche Region**

## Schritte in der Konsole
1. EC2 → **Load Balancers** → `web-alb` → Tab **Listeners and rules**.
2. `HTTPS:443` anklicken → Tab **Certificates** → **Add certificate**.
3. Zertifikat `shop.example.com` markieren → **Include as pending below**.
4. **Add pending certificates**.
5. Shop auf eigene Server leiten: [Host-Regel](host-regeln-anlegen.md) bei `HTTPS:443`.
6. [DNS-Eintrag](../route53/alias-auf-alb-oder-cloudfront.md) von `shop.example.com` auf den Load Balancer.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| viele Subdomains | ein Zertifikat für `*.example.com`: [Wildcard](../acm/wildcard-zertifikat-mit-mehreren-namen.md) |
| Standard-Zertifikat ersetzen | Tab **Certificates** → **Change default** |
| Webseite über CloudFront | [Zertifikat in us-east-1](../acm/zertifikat-fuer-cloudfront-in-us-east-1.md) |

## Prüfen
Beide Adressen mit `https://` öffnen: keine Warnung. Klick auf das Schloss zeigt den passenden Namen.

## Typische Fehler
- Warnung im Browser → Der Name steht in keinem Zertifikat.
- Zertifikat nicht wählbar → Es ist nicht **Issued** oder liegt in einer anderen Region.
- Zertifikat gut, Seite falsch → Host-Regel fehlt.
- Standard-Zertifikat lässt sich nicht entfernen → Mit **Change default** ersetzen.

## Aufräumen
Tab **Certificates** → Zertifikat markieren → **Remove**. Danach in ACM löschen, wenn es niemand mehr braucht. Der Load Balancer kostet weiter.

## Mehr dazu
[Load Balancer einfach erklärt](einfach-erklaert.md) · [AWS: Zertifikate](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/https-listener-certificates.html) · [AWS: Zertifikat ersetzen](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-update-certificates.html)
