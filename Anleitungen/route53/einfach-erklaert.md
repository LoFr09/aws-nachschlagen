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
| Name zeigt auf eine IP | [DNS Einträge](dns-eintraege.md) |
| Name folgt einem anderen Namen | [DNS Einträge](dns-eintraege.md) |
| Name zeigt auf Load Balancer oder CloudFront | [Alias](alias.md) |
| Mail, Nachweis-Text, Telefon | [DNS Einträge](dns-eintraege.md) |
| Name nur intern im Netz | [Interne Zone](interne-zone.md) |
| Bei Ausfall auf Ersatz wechseln | [Failover](failover.md) |
| 10 % auf die neue Version | [Prozent (Weighted)](prozent-weighted.md) |
| Je nach Land andere Seite | [Nach Land](nach-land.md) |
| Schnellste Region für den Benutzer | [Schnellste Region](schnellste-region.md) |
| Subdomain gehört einem anderen Team | [Subdomain abgeben](subdomain-abgeben.md) |
| Firmennetz und VPC fragen sich gegenseitig | [Resolver](resolver.md) |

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
