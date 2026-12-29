[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Alias-Record auf Load Balancer oder CloudFront setzen

**Dienst:** Route 53 · **Stichwörter:** route53, alias, alias record, a record alias, alb, load balancer, cloudfront, distribution, zone apex, canonicalhostedzoneid, z2fdtndataqyw2, evaluate target health, cname, dns

## Ziel
Ein Alias ist ein DNS-Eintrag auf einen AWS-Dienst. So führt `www.example.com` zum Load Balancer oder zu CloudFront. Er geht auch auf der Domain selbst, ein CNAME nicht.

## Voraussetzungen
- Eine [Hosted Zone](hosted-zone-und-a-record.md) (Verzeichnis der Einträge).
- Load Balancer mit Scheme **internet-facing**, oder CloudFront.
- Bei CloudFront: `www.example.com` ist dort als alternativer Domainname eingetragen, mit ACM-Zertifikat aus `us-east-1`.

## Schritte in der Konsole
1. Route 53 → Zone öffnen → **Create record**.
2. Record name `www`, Typ **A**.
3. Schalter **Alias** einschalten.
4. Ziel wählen:
   - «Alias to Application and Classic Load Balancer» → Region → Load Balancer
   - «Alias to CloudFront distribution» → Distribution
5. **Simple routing** → **Create records**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Domain ohne `www` | Record name leer lassen |
| auch über IPv6 | zweiter Alias mit Typ **AAAA**, das Ziel muss IPv6 können |
| bei Ausfall nicht mehr antworten | **Evaluate target health** auf **Yes**, geht bei CloudFront nicht |

## Prüfen
1. Zone → **Test record** → `www`, Typ **A** → **Get response**. Erwartet: `NOERROR` und IP-Adressen.
2. `http://www.example.com` im Browser zeigt die Seite.

## Typische Fehler
- Ziel nicht wählbar → falsche Region, oder Typ ist nicht **A** oder **AAAA**.
- Seite nur intern erreichbar → Load Balancer ist `internal`. Neu bauen.
- CloudFront zeigt einen Fehler → alternativer Domainname fehlt.
- Name besteht als CNAME → löschen.

## Aufräumen
Zuerst Eintrag löschen, dann Load Balancer (kostet laufend) oder Distribution.

## Mehr dazu
[Route 53 einfach erklärt](einfach-erklaert.md) · [Policy: Einträge ändern](../../Policy/route53/route53-eintraege-aendern.md) · [AWS-Doku](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-choosing-alias-non-alias.html)
