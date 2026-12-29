[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# TTL aktivieren, damit Items von selbst ablaufen

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, ttl, time to live, ablauf, ablaufzeit, expiration, epoch, unix zeit, sekunden, update-time-to-live, describe-time-to-live, automatisch löschen, session

## Ziel
TTL ist ein Ablaufdatum. Ist es vorbei, löscht DynamoDB den Eintrag von selbst.

## Voraussetzungen
[Tabelle `Bestellungen`](tabelle-mit-partition-sort-key-und-gsi.md)

## Schritte in der Konsole
1. DynamoDB → **Tables** → `Bestellungen` → Reiter **Additional settings**.
2. **Time to Live (TTL)** → **Turn on**.
3. **TTL attribute name** `ablaufZeit` → bestätigen.
4. Ablaufzeit ausrechnen: CloudShell (Terminal oben in der Konsole) öffnen. Die Zahl sind Sekunden seit 1970:
```bash
date -d '+1 hour' +%s
```
5. **Explore table items** → **Create item** → **Add new attribute** → **Number** → `ablaufZeit` = diese Zahl.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nach 30 Tagen | `'+30 days'` |
| am 31. Januar | `date -d '2027-01-31' +%s` |
| Lambda setzt die Zeit (Python) | `int(time.time()) + 3600` |
| Gelöschtes aufbewahren | [Streams](streams-aktivieren.md) einschalten |

## Prüfen
**Additional settings** → **Time to Live (TTL)**: Status **On**, Attribut `ablaufZeit`. Das Löschen dauert bis zu zwei Tage. Warte nicht darauf.

## Typische Fehler
- Einträge bleiben → Name anders geschrieben, z. B. `ablaufzeit`.
- Einträge bleiben → Zahl als String gespeichert, oder Millisekunden statt Sekunden.
- Abgelaufene Einträge erscheinen noch → normal, in der Abfrage filtern.
- TTL fehlt nach einem Restore → auf der neuen Tabelle neu einschalten.

## Aufräumen
TTL am selben Ort ausschalten. TTL selbst kostet nichts, die Tabelle schon.

## Mehr dazu
[DynamoDB einfach erklärt](einfach-erklaert.md) · [AWS: TTL einschalten](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/time-to-live-ttl-how-to.html)
