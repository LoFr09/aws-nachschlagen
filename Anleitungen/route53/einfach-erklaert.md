[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler)

# Route 53 einfach erklärt

**Dienst:** Route 53 · **Stichwörter:** route53, dns, einfach erklärt, überblick, welcher eintrag, welches routing, hosted zone, unbekannte aufgabe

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
| Name zeigt auf eine IP | [A, bei IPv6 AAAA](dns-eintraege-verstehen-und-eintragen.md) |
| Name folgt einem anderen Namen | [CNAME](dns-eintraege-verstehen-und-eintragen.md) |
| Name zeigt auf Load Balancer oder CloudFront | [Alias](alias-auf-alb-oder-cloudfront.md) |
| Mail, Nachweis-Text, Telefon | [MX, TXT, SRV](dns-eintraege-verstehen-und-eintragen.md) |
| Name nur intern im Netz | [Private Hosted Zone](private-hosted-zone-mehrere-vpcs.md) |
| Bei Ausfall auf Ersatz wechseln | [Failover](health-check-und-failover-routing.md) |
| 10 % auf die neue Version | [Weighted](weighted-routing.md) |
| Je nach Land andere Seite | [Geolocation](geolocation-routing.md) |
| Schnellste Region für den Benutzer | [Latency](latency-routing.md) |
| Subdomain gehört einem anderen Team | [Delegieren mit NS](subdomain-an-andere-zone-delegieren.md) |
| Firmennetz und VPC fragen sich gegenseitig | [Resolver Endpoints](resolver-endpoint-inbound-outbound.md) |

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
