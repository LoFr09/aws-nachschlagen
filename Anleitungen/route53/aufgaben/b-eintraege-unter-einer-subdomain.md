[Startseite](../../../README.md) · [Route 53](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# DNS für eine Bäckerei: eigene Mailserver und Telefon

**Dienst:** Route 53 · **Stichwörter:** subdomain, a record, ttl, cname, mx, spf, txt, srv, mailserver, telefon, sip, udp

## Aufgabe

Zone `example.com`, Domain `brot.example.com`. Du darfst nur diese Domain und Namen darunter anlegen.

1. Die Domain zeigt auf `203.0.113.45`. Andere dürfen sich das höchstens zwei Minuten merken.
2. `shop.<Domain>` führt immer zur gleichen Adresse wie die Domain.
3. `post.<Domain>` hat `198.51.100.21`, `ersatz.<Domain>` hat `198.51.100.22`.
4. Mail an die Domain geht zu `post`, nur bei Ausfall zu `ersatz`.
5. Nur diese zwei Server dürfen Mail senden, alles andere wird abgewiesen.
6. Der Text `kassen-id=77af` steht auf der Domain.
7. Telefone suchen `_sip._udp.<Domain>` und finden `tel.example.net`, Port 5061, Priorität 5, Gewicht 50.

## Lösung

<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

Vorne: `brot.example.com` ohne `example.com` ergibt `brot`.

| Name | Typ | TTL | Wert |
|---|---|---|---|
| `brot` | A | 120 | `203.0.113.45` |
| `shop.brot` | CNAME | 300 | `brot.example.com` |
| `post.brot` | A | 300 | `198.51.100.21` |
| `ersatz.brot` | A | 300 | `198.51.100.22` |
| `brot` | MX | 300 | `10 post.brot.example.com`<br>`20 ersatz.brot.example.com` |
| `brot` | TXT | 300 | `"v=spf1 a:post.brot.example.com a:ersatz.brot.example.com -all"`<br>`"kassen-id=77af"` |
| `_sip._udp.brot` | SRV | 300 | `5 50 5061 tel.example.net` |

Warum so?
- «Führt immer zur gleichen Adresse» heisst CNAME auf die Domain. Eine zweite IP müsste jemand von Hand nachführen.
- «Nur bei Ausfall» heisst grössere Zahl beim MX. Welche Zahlen genau, ist egal.
- SPF und `kassen-id` haben denselben Namen und Typ. Also **ein** Eintrag mit zwei Zeilen.
- «Abgewiesen» heisst `-all`.

</details>

## Prüfen

`dig +short @NAMESERVER brot.example.com MX` zeigt beide Server. Den Name Server liest du im NS-Eintrag der Zone ab.

## Wenn es nicht geht

- «nicht berechtigt» → im Namen fehlt `.brot` am Schluss.
- Mehr Hilfe: [DNS-Einträge verstehen](../dns-eintraege-verstehen-und-eintragen.md)

## Aufräumen

Nur die eigenen Einträge löschen. NS und SOA bleiben.
