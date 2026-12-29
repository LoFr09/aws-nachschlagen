[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Visibility Timeout richtig setzen

**Dienst:** SQS · **Stichwörter:** sqs, visibility timeout, doppelt verarbeitet, change-message-visibility, in flight, VisibilityTimeout, lambda timeout sechsfach, nachricht verlängern, freigeben

## Ziel
Holt jemand eine Nachricht ab, ist sie für alle anderen versteckt. Das Visibility Timeout sagt, wie lange. Es muss länger sein als die Arbeit an der Nachricht, sonst wird sie doppelt verarbeitet.

## Schritte in der Konsole
1. SQS → Queue wählen → **Edit**.
2. **Visibility timeout** setzen, z. B. `3` Minuten.
3. **Save**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Visibility timeout |
|---|---|
| Eigenes Programm (Worker) | mindestens die längste Arbeitszeit |
| Lambda mit 30 Sekunden Timeout | 6 × 30 = `3` Minuten |
| Nichts angegeben | Standard ist 30 Sekunden |
| Sehr lange Arbeit | höchstens 12 Stunden |

## Prüfen
1. **Send and receive messages** → Nachricht senden → **Poll for messages**.
2. Nicht löschen. Nochmals **Poll for messages**: Sie fehlt, weil sie versteckt ist.
3. Nach Ablauf der Zeit nochmals: Sie ist wieder da.

## Typische Fehler
- Nachricht wird doppelt verarbeitet → Zeit ist kürzer als die Arbeit. Erhöhen.
- Trigger für Lambda lässt sich nicht anlegen → Timeout der Funktion ist länger als das Visibility Timeout. Zuerst die Queue ändern.
- Nach einem Absturz dauert der nächste Versuch lange → Zeit ist zu hoch. Senken.

## Aufräumen
Testnachricht löschen. Testqueue: wählen → **Delete**.

## Mehr dazu
[SQS einfach erklärt](einfach-erklaert.md) · [Lambda mit SQS-Trigger](../lambda/sqs-trigger.md) · [AWS: Visibility Timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html) · [AWS: Queue für Lambda](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html)
