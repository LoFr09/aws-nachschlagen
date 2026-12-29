[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Hosted Zone anlegen und A-Record eintragen (öffentlich und privat)

**Dienst:** Route 53 · **Stichwörter:** route53, route 53, hosted zone, public hosted zone, private hosted zone, a record, a-eintrag, dns, record, ttl, change-resource-record-sets, upsert, name server, ns, vpc dns

## Ziel
Eine Hosted Zone ist das Telefonbuch einer Domain. Ein A-Record darin sagt: Dieser Name hat diese IP. Öffentlich gilt für alle, privat nur in deiner VPC (eigenes Netz).

## Voraussetzungen
- Öffentlich: beim Registrar (Verkäufer der Domain) müssen die vier Name Server der Zone stehen.
- Privat: VPC mit [DNS eingeschaltet](../vpc/dns-einstellungen-und-dhcp-options.md).

## Schritte in der Konsole
**Zone**
1. Route 53 → **Hosted zones** → **Create hosted zone** → `example.com`.
2. **Public hosted zone** oder **Private hosted zone** wählen. Privat: Region und VPC angeben.
3. **Create hosted zone**. NS und SOA stehen schon drin, nicht löschen.

**A-Record**

4. **Create record** → Record name `www`, Typ **A**.
5. Value `203.0.113.10`, TTL `300`, **Simple routing** → **Create records**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nur intern, `db.firma.internal` | private Zone `firma.internal`, Name `db`, private IP |
| Domain ohne `www` | Record name leer lassen |
| CNAME, MX, TXT, SRV | [Einträge abschreiben](dns-eintraege-verstehen-und-eintragen.md) |
| Load Balancer oder CloudFront | [Alias](alias-auf-alb-oder-cloudfront.md) |

## Prüfen
- Öffentlich: **Test record** → `www` → **Get response**. Erwartet: `NOERROR` und `203.0.113.10`.
- Privat: auf einer Instanz in der VPC `getent hosts db.firma.internal`.

## Typische Fehler
- `www.example.com.example.com` → bei Record name nur `www` eintragen.
- Test stimmt, Internet nicht → Name Server beim Registrar fehlen.
- Privat keine Antwort → VPC nicht verknüpft oder DNS dort aus.

## Aufräumen
Zuerst eigene Einträge, dann die Zone löschen. Sie kostet pro Monat.

## Mehr dazu
[Route 53 einfach erklärt](einfach-erklaert.md) · [Policy: Einträge ändern](../../Policy/route53/route53-eintraege-aendern.md) · [AWS-Doku](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/CreatingHostedZone.html)
