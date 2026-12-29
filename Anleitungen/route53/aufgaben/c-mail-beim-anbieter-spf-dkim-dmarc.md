[Startseite](../../../README.md) · [Route 53](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# DNS für eine Arztpraxis: Mail bei einem Anbieter (SPF, DKIM, DMARC)

**Dienst:** Route 53 · **Stichwörter:** apex, zonenspitze, mx, mailanbieter, spf include, dkim, _domainkey, dmarc, _dmarc, txt, cname, leerer name

## Aufgabe

Zone `example.com`, Domain ebenfalls `example.com`. Die Mail läuft bei einem fremden Anbieter.

1. Mail an die Domain geht zu `mx1.example.net`, bei Ausfall zu `mx2.example.net`.
2. Senden darf nur, wen der Anbieter unter `spf.example.net` erlaubt. Alles andere wird abgewiesen.
3. Der Anbieter verlangt für die Signatur (DKIM), dass `s1._domainkey.<Domain>` immer `s1.dkim.example.net` folgt.
4. Empfänger lesen unter `_dmarc.<Domain>` den Text `v=DMARC1; p=reject`.
5. `webmail.<Domain>` folgt immer `login.example.net`.

## Lösung

<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

Domain und Zone sind gleich. Für die Domain selbst bleibt der Name **leer**.

| Name | Typ | TTL | Wert |
|---|---|---|---|
| *(leer)* | MX | 300 | `10 mx1.example.net`<br>`20 mx2.example.net` |
| *(leer)* | TXT | 300 | `"v=spf1 include:spf.example.net -all"` |
| `s1._domainkey` | CNAME | 300 | `s1.dkim.example.net` |
| `_dmarc` | TXT | 300 | `"v=DMARC1; p=reject"` |
| `webmail` | CNAME | 300 | `login.example.net` |

Warum so?
- Die Mailserver gehören dem Anbieter. Ihre A-Einträge stehen in **seiner** Zone, du legst keine an.
- «Wen der Anbieter erlaubt» heisst `include:`. Ändert der Anbieter seine Server, stimmt dein SPF weiter.
- DMARC hat einen **anderen Namen** (`_dmarc`). Darum ist es ein eigener TXT-Eintrag und keine zweite Zeile beim SPF.

Kurz gemerkt: SPF sagt, **wer** senden darf. DKIM **unterschreibt** die Mail. DMARC sagt, **was passiert**, wenn beides nicht stimmt.

</details>

## Prüfen

`dig +short @NAMESERVER _dmarc.example.com TXT` zeigt den DMARC-Text.

## Wenn es nicht geht

- Eintrag heisst `example.com.example.com` → das Feld **Datensatzname** muss leer sein.
- Mehr Hilfe: [DNS-Einträge verstehen](../dns-eintraege-verstehen-und-eintragen.md)

## Aufräumen

Nur die eigenen Einträge löschen. NS und SOA bleiben.
