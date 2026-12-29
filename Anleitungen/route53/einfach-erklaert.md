[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Route 53 einfach erklärt

## Ziel
Route 53 ist ein Telefonbuch: Name rein, Adresse raus.

## Wörter
| Wort | Heisst |
|---|---|
| Hosted Zone | das Telefonbuch für eine Domain |
| Record (Datensatz) | eine Zeile darin |
| TTL | so viele Sekunden merken sich andere die Antwort |
| Alias | Verweis auf einen AWS-Dienst |
| Public / Private | für alle / nur in deinen VPCs |

## Was nehme ich?
| In der Aufgabe steht | Nimm |
|---|---|
| Name zeigt auf eine IP | [DNS-Einträge machen (Webseite, Mail, Telefon)](dns-eintraege-machen-webseite-mail-telefon.md) |
| Name folgt einem anderen Namen | [DNS-Einträge machen (Webseite, Mail, Telefon)](dns-eintraege-machen-webseite-mail-telefon.md) |
| Name zeigt auf Load Balancer oder CloudFront | [Domain auf Load Balancer oder CloudFront zeigen (Alias)](domain-auf-load-balancer-oder-cloudfront-zeigen-alias.md) |
| Mail, Nachweis-Text, Telefon | [DNS-Einträge machen (Webseite, Mail, Telefon)](dns-eintraege-machen-webseite-mail-telefon.md) |
| Name nur intern im Netz | [Interne Namen in mehreren Netzen (Private Hosted Zone)](interne-namen-in-mehreren-netzen-private-hosted-zone.md) |
| Bei Ausfall auf Ersatz wechseln | [Bei Ausfall auf Ersatz wechseln (Failover)](bei-ausfall-auf-ersatz-wechseln-failover.md) |
| 10 % auf die neue Version | [Besucher nach Prozent aufteilen (Weighted)](besucher-nach-prozent-aufteilen-weighted.md) |
| Je nach Land andere Seite | [Je nach Land andere Adresse (Geolocation)](je-nach-land-andere-adresse-geolocation.md) |
| Schnellste Region für den Benutzer | [Besucher zur schnellsten Region schicken (Latency)](besucher-zur-schnellsten-region-schicken-latency.md) |
| Subdomain gehört einem anderen Team | [Subdomain jemand anderem geben (Delegieren)](subdomain-jemand-anderem-geben-delegieren.md) |
| Firmennetz und VPC fragen sich gegenseitig | [DNS zwischen Firma und AWS verbinden (Resolver)](dns-zwischen-firma-und-aws-verbinden-resolver.md) |

## Neue Aufgabe? So gehst du vor
1. Wie heisst die Zone, wie die Domain? Oft nicht gleich.
2. Pro Satz der Aufgabe einen Eintrag aufschreiben: Name, Typ, Wert.
3. Eintragen. Name kurz, Wert ganz.

## Prüfen
Zone öffnen → **Datensatz testen**. Antwort mit der Aufgabe vergleichen.

## Typische Fehler
- Name steht doppelt (`www.example.com.example.com`) → beim Namen nur den vorderen Teil schreiben.
- CNAME auf der Domain selbst geht nicht → A oder Alias nehmen.
- Alte Antwort → TTL abwarten.

---

**Dienst:** Route 53 · **Stichwörter:** route53, dns, einfach erklärt, überblick, welcher eintrag, welches routing, hosted zone, unbekannte aufgabe
