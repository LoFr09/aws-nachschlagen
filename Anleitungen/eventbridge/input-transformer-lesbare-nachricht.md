[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lesbare Nachricht statt JSON mit dem Input Transformer

**Dienst:** EventBridge, SNS · **Stichwörter:** eventbridge, input transformer, inputpathsmap, inputtemplate, lesbare mail, nachricht umformen, text statt json, put-targets, sns

## Ziel
EventBridge schickt normal ein langes JSON. Der Input Transformer macht daraus einen lesbaren Text, z. B. für eine Mail.

## Voraussetzungen
Topic `bestell-mail` mit bestätigter Mail: [Topic mit E-Mail-Abo](../sns/topic-mit-email-abo.md).

## Schritte in der Konsole
1. EventBridge → **Event buses** → `default` → **Rules** → **Create rule** → **Advanced Builder**.
2. Name `bestellung-als-mail`, **Rule with an event pattern** → **Next**.
3. **Custom pattern (JSON editor)**, einfügen → **Next**.
   ```json
   {
     "source": ["firma.webshop"],
     "detail-type": ["Bestellung erstellt"]
   }
   ```
4. **AWS service** → **SNS topic** → `bestell-mail`.
5. **Additional settings** → **Configure target input** → **Input transformer** → **Configure input transformer**.
6. Input path, hier holst du die Werte aus dem Event:
   ```json
   {"nr": "$.detail.id", "betrag": "$.detail.betrag", "zeit": "$.time"}
   ```
7. Template, hier schreibst du den Text:
   ```text
   "Neue Bestellung <nr> über <betrag> Franken."
   "Eingegangen um <zeit> (UTC)."
   ```
8. **Confirm** → **Next** bis **Create rule**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Instanz stoppt | `{"id": "$.detail.instance-id", "status": "$.detail.state"}` |
| Datei in S3 | `{"datei": "$.detail.object.key"}` |
| Lambda oder SQS braucht JSON | Template `{"nummer": <nr>, "betrag": <betrag>}` |
| Immer derselbe Text | statt Input transformer **Constant (JSON text)** |

## Prüfen
**Event buses** → **Send events**: Source `firma.webshop`, Detail type `Bestellung erstellt`, Detail `{"id": "A-100", "betrag": 250}`. Die Mail sagt «Neue Bestellung A-100 über 250 Franken.»

## Typische Fehler
- Template abgelehnt → jede Textzeile braucht eigene Anführungszeichen.
- Wert fehlt in der Mail → Pfad ist falsch. EventBridge meldet das nicht.
- Zeit stimmt nicht → `$.time` ist immer UTC (Weltzeit).

## Aufräumen
Regel löschen, dann Topic.

## Mehr dazu
[EventBridge einfach erklärt](einfach-erklaert.md) · [Üben](aufgaben/mail-wenn-instanz-stoppt.md) · [Topic Policy](../../Policy/sqs-sns/sns-topic-policy-eventbridge.md) · [AWS: Input Transformer](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-transform-target-input.html)
