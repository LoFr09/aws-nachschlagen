[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Filter Policy: Abo bekommt nur passende Nachrichten

**Dienst:** SNS, SQS · **Stichwörter:** sns, filter policy, FilterPolicy, FilterPolicyScope, MessageBody, MessageAttributes, nachricht filtern, numeric, NumberOfNotificationsFilteredOut

## Ziel
Ein Filter am Abo: Der Empfänger bekommt nur Nachrichten, die passen. Hier nur Bestellungen ab 100 Franken.

## Voraussetzungen
Ein Topic mit Abo, z. B. aus [Fan-out an zwei Queues](fanout-an-zwei-queues.md).

## Schritte in der Konsole
1. SNS → **Subscriptions** → Abo wählen → **Edit**.
2. **Subscription filter policy** aufklappen und einschalten.
3. Scope **Message body** wählen. Dann schaut der Filter in den Text, und der muss JSON sein.
4. Einfügen → **Save changes**.
   ```json
   {
     "typ": ["bestellung"],
     "betrag": [{ "numeric": [">=", 100] }]
   }
   ```

Mehrere Felder: Alle müssen passen. Mehrere Werte in einer Liste: Einer reicht.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Filtern nach Attribut (Etikett an der Nachricht) | Scope **Message attributes** |
| Bestellung oder Retoure | `"typ": ["bestellung", "retoure"]` |
| Alles ausser Test | `"typ": [{"anything-but": ["test"]}]` |
| Beginnt mit «CH-» | `"nr": [{"prefix": "CH-"}]` |

## Prüfen
Bis zu 15 Minuten warten. Dann Topic → **Publish message**, zweimal:
```json
{"typ": "bestellung", "betrag": 250}
```
```json
{"typ": "bestellung", "betrag": 20}
```
Nur die Nachricht mit 250 kommt an.

## Typische Fehler
- Nichts kommt an → Scope passt nicht zur Nachricht.
- Alles kommt an → Filter ist noch nicht aktiv. Warten.
- Zahl passt nicht → im JSON steht sie in Anführungszeichen. Diese weglassen.

## Aufräumen
Am Abo die Filter Policy ausschalten, oder Abo, Topic und Queue löschen.

## Mehr dazu
[SNS einfach erklärt](einfach-erklaert.md) · [Üben](aufgaben/nur-bestimmte-nachrichten-zustellen.md) · [AWS: Filter Policys](https://docs.aws.amazon.com/sns/latest/dg/sns-subscription-filter-policies.html) · [AWS: Zahlen vergleichen](https://docs.aws.amazon.com/sns/latest/dg/numeric-value-matching.html)
