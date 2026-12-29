[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# EventBridge-Regel mit Event Pattern (Beispiel: S3-Upload an SQS)

**Dienst:** EventBridge, S3, SQS · **Stichwörter:** eventbridge, regel, rule, event pattern, ereignismuster, s3 object created, aws.s3, detail-type, put-rule, put-targets, test-event-pattern, queue policy, eventbridge auf bucket aktivieren

## Ziel
Eine Regel wartet auf ein Ereignis und startet dann etwas. Hier: Kommt eine Datei in den Bucket `firma-reports`, geht eine Nachricht in die Queue `s3-ereignisse-queue`.

## Voraussetzungen
Bucket und [Queue](../sqs/queue-mit-dead-letter-queue.md) (Warteschlange) bestehen.

## Schritte in der Konsole
1. Nur bei S3: Bucket → **Properties** → **Event notifications** → **Amazon EventBridge** → **Edit** → **On** → **Save changes**.
2. EventBridge → **Event buses** → `default` → **Rules** → **Create rule** → **Advanced Builder**.
3. Name `s3-upload-an-queue`, **Rule with an event pattern** → **Next**.
4. **Custom pattern (JSON editor)**: das Muster einfügen → **Next**.
   ```json
   {
     "source": ["aws.s3"],
     "detail-type": ["Object Created"],
     "detail": {
       "bucket": { "name": ["firma-reports"] },
       "object": { "key": [{ "prefix": "eingang/" }] }
     }
   }
   ```
5. **AWS service** → **SQS queue** → `s3-ereignisse-queue`.
6. Fragt die Konsole nach einer Rolle: **Create a new role for this specific resource**.
7. **Next** bis **Create rule**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Instanz stoppt | Muster aus [dieser Übung](aufgaben/mail-wenn-instanz-stoppt.md) |
| Mail statt Queue | Ziel **SNS topic** |
| Funktion starten | Ziel **Lambda function** |
| Nur PDF | [Filter zum Abschreiben](event-pattern-filter-varianten.md) |
| Zu einer Uhrzeit | [Zeitplan](regel-mit-zeitplan.md) |

## Prüfen
Etwa 5 Minuten warten, Datei nach `eingang/` hochladen. Queue → **Poll for messages** zeigt `Object Created`.

## Typische Fehler
- Regel löst nie aus → EventBridge am Bucket ist aus, oder das Muster hat einen Schreibfehler.
- Muster abgelehnt → jeder Wert muss in `[...]` stehen.
- Ziel bekommt nichts → Recht fehlt. Ziel entfernen und neu hinzufügen.

## Aufräumen
Regel löschen, dann Queue. Am Bucket EventBridge auf **Off**.

## Mehr dazu
[EventBridge einfach erklärt](einfach-erklaert.md) · [Fehlersuche](fehlersuche-regel-loest-nicht-aus.md) · [AWS: Regel anlegen](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-rule-wizard.html)
