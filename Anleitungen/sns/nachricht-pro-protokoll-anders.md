[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Pro Protokoll einen anderen Text senden

**Dienst:** SNS · **Stichwörter:** sns, message-structure json, message structure, default, sms kurz, email lang, sqs json, verschiedene texte, InvalidParameter, No default entry in JSON message body

## Ziel
Einmal senden, verschiedene Texte: Die Mail ist ausführlich, die SMS kurz, die Queue bekommt JSON.

## Voraussetzungen
Ein Topic mit mehreren Abos, z. B. [Mail](topic-mit-email-abo.md) und [Queue](fanout-an-zwei-queues.md).

## Schritte in der Konsole
1. SNS → Topic → **Publish message**. Bei Subject `Stoerung web-1` eintragen.
2. **Custom payload for each delivery protocol** wählen.
3. Text einfügen. `default` muss immer da sein.
   ```json
   {
     "default": "Server web-1 ist ausgefallen.",
     "email": "Server web-1 ist ausgefallen.\nBitte im Dashboard nachsehen.",
     "sms": "web-1 down",
     "sqs": "{\"server\":\"web-1\",\"status\":\"down\"}"
   }
   ```
4. **Publish message**.

Jeder Wert ist ein Text in Anführungszeichen. Darum steht im JSON für SQS vor jedem inneren `"` ein `\`.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Schlüssel |
|---|---|
| Lambda bekommt eigenen Text | `"lambda"` |
| Webhook bekommt eigenen Text | `"https"` |
| Alle bekommen dasselbe | **Identical payload for all delivery protocols** |
| Python sendet | `publish(..., MessageStructure="json")` |

## Prüfen
Die Mail hat zwei Zeilen. In der Queue zeigt **Poll for messages** den Server und `down`. Ohne [Raw](raw-message-delivery.md) steht das im Feld `Message`.

## Typische Fehler
- Senden scheitert → `default` fehlt.
- Senden scheitert bei `sqs` → der Wert ist kein Text. Mit `\"` schreiben.
- Empfänger bekommt das ganze JSON → in Schritt 2 die falsche Auswahl, oder im Code fehlt `MessageStructure`.

## Aufräumen
Nichts. Testabos und Topic löschen.

## Mehr dazu
[SNS einfach erklärt](einfach-erklaert.md) · [AWS: Texte pro Plattform](https://docs.aws.amazon.com/sns/latest/dg/sns-send-custom-platform-specific-payloads-mobile-devices.html)
