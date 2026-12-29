[Startseite](../../../README.md) · [Route 53](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# DNS für ein Festival: IPv6, Wildcard, zwei Server und CAA

**Dienst:** Route 53 · **Stichwörter:** aaaa, ipv6, wildcard, sternchen, zwei ip adressen, caa, zertifikat, acm, keine mail, null spf, subdomain

## Aufgabe

Zone `example.com`, Domain `fest.example.com`.

1. Die Domain zeigt auf zwei Webserver: `203.0.113.61` und `203.0.113.62`.
2. Die Domain ist auch über IPv6 erreichbar: `2001:db8::61`.
3. `tickets.<Domain>` hat die eigene Adresse `203.0.113.70`.
4. **Jeder andere** Name unter der Domain, zum Beispiel `buehne3.<Domain>`, folgt der Domain.
5. Nur Amazon darf Zertifikate für die Domain ausstellen.
6. Von der Domain wird nie Mail verschickt. Jede solche Mail wird abgewiesen.

## Lösung

<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

In jeden Namen gehört `fest`.

| Name | Typ | TTL | Wert |
|---|---|---|---|
| `fest` | A | 300 | `203.0.113.61`<br>`203.0.113.62` |
| `fest` | AAAA | 300 | `2001:db8::61` |
| `tickets.fest` | A | 300 | `203.0.113.70` |
| `*.fest` | CNAME | 300 | `fest.example.com` |
| `fest` | CAA | 300 | `0 issue "amazon.com"` |
| `fest` | TXT | 300 | `"v=spf1 -all"` |

Warum so?
- Zwei Adressen für denselben Namen sind **ein** A-Eintrag mit zwei Zeilen.
- IPv6 ist ein anderer Typ (AAAA). Darum darf er neben dem A-Eintrag stehen.
- `*` gilt nur für Namen, die es sonst nicht gibt. `tickets` hat einen eigenen Eintrag und behält ihn.
- `*.fest` gilt **nicht** für `fest` selbst. Die Domain braucht ihre eigenen Einträge.
- `v=spf1 -all` erlaubt niemanden und weist alle ab.

</details>

## Prüfen

```bash
dig +short @NAMESERVER buehne3.fest.example.com A   # beide Webserver
dig +short @NAMESERVER tickets.fest.example.com A   # 203.0.113.70
```

## Wenn es nicht geht

- CAA wird abgelehnt → `amazon.com` braucht Anführungszeichen, die `0` und `issue` nicht.
- Mehr Hilfe: [DNS-Einträge verstehen](../dns-eintraege-verstehen-und-eintragen.md)

## Aufräumen

Nur die eigenen Einträge löschen. NS und SOA bleiben.
