[Startseite](../../../README.md) · [SNS](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

# Nachrichten verteilen

## Aufgabe
Ein Shop schickt alle Meldungen an ein Topic. Die Queue `versand` soll nur Bestellungen bekommen, die Queue `retouren` nur Retouren.

## Lösung
<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

Ein Topic, zwei Queues, an jedem Abo ein Filter.

1. SNS → **Create topic** → **Standard**, Name `shop-ereignisse`.
2. SQS → Queues `versand` und `retouren` anlegen.
3. In jeder Queue **Subscribe to Amazon SNS topic** → `shop-ereignisse` → **Save**.
4. SNS → **Subscriptions** → Abo von `versand` → **Edit** → **Subscription filter policy** einschalten.
5. Scope **Message attributes** wählen, einfügen → **Save changes**.

   ```json
   { "typ": ["bestellung"] }
   ```

6. Beim Abo von `retouren` dasselbe mit `"retoure"`.

Steht der Typ im Text statt als Attribut (Etikett), wähle den Scope **Message body**. Mehr: [Filter Policy](../nachrichten-filtern.md)

</details>

## Prüfen
1. Topic → **Publish message**, Text `Bestellung 17`.
2. **Message attributes**: Type **String**, Name `typ`, Value `bestellung` → **Publish message**.
3. Die Nachricht liegt nur in `versand`.

## Wenn es nicht geht
- Niemand bekommt etwas → Attribut fehlt beim Senden, oder der Scope passt nicht.
- Alle bekommen alles → Filter nicht gespeichert oder noch nicht aktiv. Bis 15 Minuten warten.

## Aufräumen
Abos, Topic, Queues löschen.

---

**Dienst:** SNS · **Stichwörter:** filter policy, filterrichtlinie, message attributes, messagebody, abonnement, sqs, fanout, bestellung, retoure, Empfänger, Jeder bekommt nur seine Nachrichten
