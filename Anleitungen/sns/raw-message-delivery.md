[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Raw Message Delivery: nur der reine Text kommt an

**Dienst:** SNS, SQS · **Stichwörter:** sns, raw message delivery, RawMessageDelivery, json hülle, envelope, Message feld, sqs body, KeyError, message attributes

## Ziel
SNS packt deine Nachricht normal in einen JSON-Umschlag mit Betreff, Zeit und mehr. Mit Raw Message Delivery kommt nur der reine Text an.

## Voraussetzungen
Ein Abo vom Typ SQS, HTTP/S oder Firehose. Bei Lambda und Mail gibt es die Einstellung nicht.

## Schritte in der Konsole
1. SNS → **Topics** → Topic öffnen.
2. Unter **Subscriptions** das Abo wählen → **Edit**.
3. **Enable raw message delivery** anhaken.
4. **Save changes**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Nimm |
|---|---|
| «Nur der Inhalt soll in der Queue stehen» | Raw einschalten |
| Attribute sollen an der SQS-Nachricht hängen | Raw einschalten |
| Empfänger braucht Betreff oder Topic-ARN | Raw aus lassen |
| Ohne Raw in Python lesen | `json.loads(body)["Message"]` |

## Prüfen
1. **Publish message** mit `{"bestellung":"A-100"}`.
2. Queue → **Poll for messages** → Nachricht öffnen: Dort steht genau `{"bestellung":"A-100"}`. Ohne Raw stünde dort `"Type" : "Notification"`.

## Typische Fehler
- Programm stürzt nach dem Umstellen ab → es sucht noch das Feld `Message`. Code anpassen.
- Attribute fehlen bei HTTP/S oder Firehose → Raw schickt sie dort nicht mit.
- Wirkt nicht → die Einstellung gilt pro Abo. Richtiges Abo prüfen.

## Aufräumen
Nichts. Zum Zurückstellen den Haken entfernen.

## Mehr dazu
[SNS einfach erklärt](einfach-erklaert.md) · [Fan-out](fanout-an-zwei-queues.md) · [Message Attributes](../sqs/message-attributes-verwenden.md) · [AWS: Raw Message Delivery](https://docs.aws.amazon.com/sns/latest/dg/sns-large-payload-raw-message-delivery.html)
