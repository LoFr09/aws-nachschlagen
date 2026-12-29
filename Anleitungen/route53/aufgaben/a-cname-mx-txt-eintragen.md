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

```bash
cat > records.json <<'JSON'
{"Changes":[
 {"Action":"UPSERT","ResourceRecordSet":{"Name":"kunde.example.com","Type":"A","TTL":300,"ResourceRecords":[{"Value":"203.0.113.10"}]}},
 {"Action":"UPSERT","ResourceRecordSet":{"Name":"www.kunde.example.com","Type":"CNAME","TTL":300,"ResourceRecords":[{"Value":"kunde.example.com"}]}},
 {"Action":"UPSERT","ResourceRecordSet":{"Name":"kunde.example.com","Type":"MX","TTL":300,"ResourceRecords":[{"Value":"10 mail.example.com"}]}},
 {"Action":"UPSERT","ResourceRecordSet":{"Name":"kunde.example.com","Type":"TXT","TTL":300,"ResourceRecords":[{"Value":"\"mein-nachweis\""}]}}
]}
JSON
aws route53 change-resource-record-sets --hosted-zone-id Z0123456789ABC --change-batch file://records.json
```

## Prüfen

```bash
dig +short kunde.example.com A        # 203.0.113.10
dig +short www.kunde.example.com      # kunde.example.com. und die IP
dig +short kunde.example.com MX       # 10 mail.example.com.
dig +short kunde.example.com TXT      # "mein-nachweis"
```

Kommt nichts, direkt einen Nameserver der Zone fragen (steht im NS-Eintrag): `dig @NAMESERVER kunde.example.com A`. Antwortet er richtig, stimmen deine Einträge, und es liegt am Cache oder an der Delegation.

## Wenn es nicht geht

- `www.kunde.example.com.kunde.example.com` → im Feld nur `www` eintragen.
- Domain und Zone sind nicht gleich (z. B. Zone `example.com`) → siehe [DNS-Einträge verstehen](../dns-eintraege-verstehen-und-eintragen.md).
- MX wird abgelehnt → Priorität oder Leerzeichen fehlt.
- Alte Antwort → TTL abwarten.

## Aufräumen

Nur die eigenen Einträge löschen. **NS und SOA bleiben**, sonst ist die Zone kaputt.

Passt zur offiziellen Beispielaufgabe: <https://skills53.ch/regionals/training/example-tasks/dns-management/>
