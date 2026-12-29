[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Aufräumen](#aufräumen)

# DNS-Einträge eintragen, ganz einfach (A, CNAME, MX, TXT, SPF, SRV)

**Dienst:** Route 53 · **Stichwörter:** route53, dns, a record, cname, mx, txt, spf, srv, datensatzname, datensatz erstellen, subdomain, changeresourcerecordsets, not authorized, nicht berechtigt, mail1, mail2, sip, www

## Ziel
Beispiel: Die Zone heisst `example.com`, die Domain in der Aufgabe `gym.example.com`.

## Die eine Regel
**Name: kurz. Wert: ganz.**

- **Name:** nur bis und mit `gym`. Den Rest hängt AWS an.
- **Wert:** den ganzen Namen, also `gym.example.com`.

## Abschreiben
Ersetze `gym` und `example.com` durch deine Namen, die Zahlen durch die aus der Aufgabe.

| Ich will | Name | Typ | Wert |
|---|---|---|---|
| Webseite | `gym` | A | `203.0.113.20` |
| www | `www.gym` | CNAME | `gym.example.com` |
| Mailserver 1 | `mail1.gym` | A | `198.51.100.11` |
| Mailserver 2 | `mail2.gym` | A | `198.51.100.12` |
| Mail empfangen | `gym` | MX | `10 mail1.gym.example.com`<br>`20 mail2.gym.example.com` |
| Mail senden (SPF) und Text | `gym` | TXT | `"v=spf1 a:mail1.gym.example.com a:mail2.gym.example.com -all"`<br>`"mein-text"` |
| Telefon | `_sip._tcp.gym` | SRV | `10 20 5060 sip.example.net` |

Zwei Werte heisst: **ein** Eintrag, zwei Zeilen.

Ist die Domain gleich wie die Zone? Dann lässt du `gym` beim Namen weg. Aus `www.gym` wird `www`, aus `gym` wird ein leeres Feld.

## Gut zu wissen
- **MX:** kleine Zahl kommt zuerst dran. Der Name ist die Domain, nicht `mx`.
- **SPF:** `-all` heisst «alle anderen abweisen».
- **SRV:** Reihenfolge ist Priorität, Gewicht, Port, Server.
- **TTL:** Sekunden. Eine Minute ist `60`.

## Prüfen
Geh die Liste in der Konsole durch:
1. Steht `gym` in **jedem** Namen?
2. Steht `gym` auch im Wert von `www`?
3. Heisst der MX nur `gym`?
4. Hat TXT beide Zeilen?
5. SRV Wort für Wort mit der Aufgabe vergleichen: `_tcp` oder `_udp`? Welche Zahl zuerst?

Meldung «nicht berechtigt»? Dann fehlt fast immer `gym` im Namen.

## Aufräumen
Nur die eigenen Einträge löschen. NS und SOA bleiben.

## Mehr dazu
Üben: [Bäckerei](aufgaben/b-eintraege-unter-einer-subdomain.md) · [Arztpraxis](aufgaben/c-mail-beim-anbieter-spf-dkim-dmarc.md) · [Festival](aufgaben/d-ipv6-wildcard-caa.md) · [Fehler finden](aufgaben/e-fehler-in-dns-eintraegen-finden.md)

AWS: [alle Eintragstypen](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/ResourceRecordTypes.html)
