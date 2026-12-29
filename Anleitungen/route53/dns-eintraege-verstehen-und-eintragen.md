[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Aufräumen](#aufräumen)

# DNS-Einträge eintragen, ganz einfach (A, CNAME, MX, TXT, SPF, SRV)

**Dienst:** Route 53 · **Stichwörter:** route53, dns, a record, cname, mx, txt, spf, srv, datensatzname, datensatz erstellen, subdomain, changeresourcerecordsets, not authorized, nicht berechtigt, mail1, mail2, sip, www

## Ziel
Einträge für die Domain `gym.example.com` in der Zone `example.com`.

**Name: kurz. Wert: ganz.**

| Ich will | Name | Typ | Wert |
|---|---|---|---|
| Webseite | `gym` | A | `203.0.113.20` |
| www | `www.gym` | CNAME | `gym.example.com` |
| Mailserver 1 | `mail1.gym` | A | `198.51.100.11` |
| Mailserver 2 | `mail2.gym` | A | `198.51.100.12` |
| Mail empfangen | `gym` | MX | `10 mail1.gym.example.com`<br>`20 mail2.gym.example.com` |
| SPF und Text | `gym` | TXT | `"v=spf1 a:mail1.gym.example.com a:mail2.gym.example.com -all"`<br>`"mein-text"` |
| Telefon | `_sip._tcp.gym` | SRV | `10 20 5060 sip.example.net` |

SRV heisst: Priorität, Gewicht, Port, Server.

## Prüfen
1. Steht `gym` in jedem Namen und im Wert von `www`?
2. Heissen MX und TXT nur `gym`? Nicht `mx` oder `txt`.
3. Stehen SPF und Text im selben Eintrag, je auf einer Zeile? Kein Leerzeichen am Zeilenende, sonst klebt AWS sie zusammen.
4. Stimmen beim SRV `_tcp` oder `_udp` und die Zahlen mit der Aufgabe?

«Nicht berechtigt»? Dann fehlt meist `gym` im Namen.

## Aufräumen
Nur eigene Einträge löschen. NS und SOA bleiben.

**Üben:** [Bäckerei](aufgaben/b-eintraege-unter-einer-subdomain.md) · [Arztpraxis](aufgaben/c-mail-beim-anbieter-spf-dkim-dmarc.md) · [Festival](aufgaben/d-ipv6-wildcard-caa.md) · [Fehler finden](aufgaben/e-fehler-in-dns-eintraegen-finden.md)
