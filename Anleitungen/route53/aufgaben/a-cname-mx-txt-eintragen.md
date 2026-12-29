[Startseite](../../../README.md) · [Route 53](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# DNS-Einträge für eine Domain anlegen (A, CNAME, MX, TXT)

**Dienst:** Route 53 · **Stichwörter:** hosted zone, a record, cname, www, mx, mailserver, priorität, txt, verifizierung, apex, zonenspitze, dig, subdomain

## Aufgabe

Für eine vorhandene Zone fehlen vier Einträge: die Domain selbst zeigt auf eine IP, `www` zeigt auf die Domain, Mails gehen an einen Mailserver und ein Text dient als Nachweis.

## Lösung

Route 53 > Gehostete Zonen > Zone > **Datensatz erstellen**:

| Name | Typ | Wert |
|---|---|---|
| *(leer)* | A | `203.0.113.10` |
| `www` | CNAME | `kunde.example.com` |
| *(leer)* | MX | `10 mail.example.com` |
| *(leer)* | TXT | `"mein-nachweis"` |

- **Leerer Name** heisst: die Domain selbst (Apex, Zonenspitze).
- **MX:** zuerst die Priorität, dann ein Leerzeichen, dann der Mailserver. Kleinere Zahl heisst zuerst.
- **TXT:** mit Anführungszeichen.
- Auf der Domain selbst ist **kein CNAME** erlaubt. Dort nimmst du A oder Alias.

## Prüfen

Jeden Namen und jeden Wert in der Liste mit der Aufgabe vergleichen.

## Wenn es nicht geht

- `www.kunde.example.com.kunde.example.com` → im Feld nur `www` eintragen.
- Domain und Zone sind nicht gleich (z. B. Zone `example.com`) → siehe [DNS-Einträge verstehen](../dns-eintraege-verstehen-und-eintragen.md).
- MX wird abgelehnt → Priorität oder Leerzeichen fehlt.
- Alte Antwort → TTL abwarten.

## Aufräumen

Nur die eigenen Einträge löschen. **NS und SOA bleiben**, sonst ist die Zone kaputt.

Passt zur offiziellen Beispielaufgabe: <https://skills53.ch/regionals/training/example-tasks/dns-management/>
