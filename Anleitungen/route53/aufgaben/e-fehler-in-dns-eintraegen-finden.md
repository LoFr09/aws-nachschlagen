[Startseite](../../../README.md) · [Route 53](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# DNS-Fehlersuche beim Velokurier: sieben Fehler finden

**Dienst:** Route 53 · **Stichwörter:** fehlersuche, cname falsch, mx reihenfolge, spf doppelt, softfail, srv name, ttl, datensatzname, nicht berechtigt

## Aufgabe

Zone `example.com`, Domain `velo.example.com`. Gewünscht ist:

- Die Domain zeigt auf `203.0.113.90`, höchstens eine Minute gemerkt. `www` folgt ihr.
- Mail geht zu `mail1` (`198.51.100.31`), nur bei Ausfall zu `mail2` (`198.51.100.32`).
- Nur `mail1` und `mail2` dürfen senden, alles andere wird abgewiesen.
- `_sip._tcp` der Domain führt zu `sip.example.net`, Port 5060, Priorität 10, Gewicht 20.

Jemand wollte das so eintragen. Finde die sieben Fehler:

| Nr. | Name | Typ | TTL | Wert |
|---|---|---|---|---|
| 1 | `velo` | A | 300 | `203.0.113.90` |
| 2 | `www.velo` | CNAME | 300 | `example.com` |
| 3 | `mail1.velo` | A | 300 | `198.51.100.31` |
| 4 | `mail2` | A | 300 | `198.51.100.32` |
| 5 | `velo` | MX | 300 | `20 mail1.velo.example.com`<br>`10 mail2.velo.example.com` |
| 6 | `velo` | TXT | 300 | `"v=spf1 a:mail1.velo.example.com ~all"` |
| 7 | `_sip._tcp` | SRV | 300 | `10 20 5060 sip.example.net` |

## Lösung

<details><summary>Zuerst selbst suchen, dann aufklappen</summary>

1. **Zeile 1:** TTL `300` sind fünf Minuten. Richtig ist `60`.
2. **Zeile 2:** Das Ziel ist die Zone statt der Domain. Richtig ist `velo.example.com`.
3. **Zeile 4:** Im Namen fehlt `velo`. Richtig ist `mail2.velo`.
4. **Zeile 5:** Die Zahlen sind vertauscht. Die kleinere kommt zuerst, also `10` bei `mail1`.
5. **Zeile 6:** `mail2` fehlt im SPF.
6. **Zeile 6:** `~all` weist nicht ab. Richtig ist `-all`.
7. **Zeile 7:** Im Namen fehlt `velo`. Richtig ist `_sip._tcp.velo`.

So ist es richtig:

| Name | Typ | TTL | Wert |
|---|---|---|---|
| `velo` | A | 60 | `203.0.113.90` |
| `www.velo` | CNAME | 300 | `velo.example.com` |
| `mail1.velo` | A | 300 | `198.51.100.31` |
| `mail2.velo` | A | 300 | `198.51.100.32` |
| `velo` | MX | 300 | `10 mail1.velo.example.com`<br>`20 mail2.velo.example.com` |
| `velo` | TXT | 300 | `"v=spf1 a:mail1.velo.example.com a:mail2.velo.example.com -all"` |
| `_sip._tcp.velo` | SRV | 300 | `10 20 5060 sip.example.net` |

</details>

## Prüfen

Geh bei jedem Eintrag drei Fragen durch: Stimmt der **ganze** Name? Stimmt der Typ? Steht im Wert der **ganze** Zielname?

## Wenn es nicht geht

Mehr Hilfe: [DNS-Einträge verstehen](../dns-eintraege-verstehen-und-eintragen.md)

## Aufräumen

Nichts, es wurde nur gelesen.
