[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Subdomain an eine eigene Hosted Zone delegieren

**Dienst:** Route 53 · **Stichwörter:** route53, subdomain, delegieren, delegation, ns record, name server, eigene zone, anderes konto, dev.example.com, nxdomain, hosted zone, parent zone

## Ziel
`dev.example.com` bekommt ein eigenes Telefonbuch (Hosted Zone), oft in einem anderen Konto. Die Hauptzone sagt nur noch: «Frag dort.» Das heisst Delegieren.

## Voraussetzungen
Die [Zone `example.com`](hosted-zone-und-a-record.md) besteht.

## Schritte in der Konsole
1. Im Konto der Subdomain: Route 53 → **Create hosted zone** → `dev.example.com`, **Public hosted zone** → **Create hosted zone**.
2. Den **NS**-Eintrag öffnen und die vier Name Server kopieren.
3. Im Konto der Hauptzone: `example.com` öffnen → **Create record**.
4. Record name `dev`, Typ **NS**, Value: die vier Server, einer pro Zeile, TTL `300`.
5. **Simple** → **Create records**.
6. Neue Einträge wie `app.dev.example.com` ab jetzt nur in der Zone `dev.example.com` anlegen.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| andere Subdomain, z. B. `shop` | Zone `shop.example.com`, Record name `shop` |
| Name Server sind vorgegeben | nur Schritte 3 bis 5 |
| nur ein paar Namen, gleiches Team | keine eigene Zone, [Einträge direkt anlegen](dns-eintraege-verstehen-und-eintragen.md) |

## Prüfen
1. Zone `dev.example.com` → A-Eintrag `app` mit `203.0.113.10` anlegen.
2. Auf dem PC: `nslookup app.dev.example.com`. Erwartet: `203.0.113.10`. Das geht nur, wenn `example.com` im Internet auf Route 53 zeigt.

## Typische Fehler
- `NXDOMAIN` → NS-Eintrag in der Hauptzone fehlt oder ist falsch.
- Zone neu angelegt → sie hat neue Name Server. NS-Eintrag anpassen.
- Mal so, mal anders → Einträge stehen in beiden Zonen. In der Hauptzone nur NS behalten.

## Aufräumen
Zuerst den NS-Eintrag `dev` in der Hauptzone löschen, dann Einträge und Zone `dev.example.com`. Jede Zone kostet pro Monat.

## Mehr dazu
[Route 53 einfach erklärt](einfach-erklaert.md) · [AWS: Subdomains](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-routing-traffic-for-subdomains.html)
