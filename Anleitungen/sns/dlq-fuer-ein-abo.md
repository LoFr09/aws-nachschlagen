[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Dead-Letter Queue für ein SNS-Abo

**Dienst:** SNS, SQS · **Stichwörter:** sns, dlq, dead-letter queue, abo, redrive policy, RedrivePolicy, deadLetterTargetArn, zustellung fehlgeschlagen, NumberOfNotificationsFailed

## Ziel
Kann SNS eine Nachricht nicht zustellen, geht sie normal verloren. Mit einer Dead-Letter Queue (DLQ, Kasten für gescheiterte Nachrichten) bleibt sie erhalten.

**Merke:** Die DLQ hängt am **Abo**, nicht am Topic.

## Voraussetzungen
Ein Topic mit Abo, hier `meldungen-topic`. Die DLQ liegt im selben Konto und in derselben Region.

## Schritte in der Konsole
1. SQS → **Create queue** → **Standard** → Name `abo-dlq`, Retention period `14` Tage → **Create queue**.
2. In der Queue **Edit** → **Access policy**: einfügen, Kontonummer anpassen → **Save**.
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Principal": { "Service": "sns.amazonaws.com" },
         "Action": "sqs:SendMessage",
         "Resource": "arn:aws:sqs:eu-central-1:111122223333:abo-dlq",
         "Condition": {
           "ArnEquals": { "aws:SourceArn": "arn:aws:sns:eu-central-1:111122223333:meldungen-topic" }
         }
       }
     ]
   }
   ```
3. SNS → **Subscriptions** → Abo wählen → **Edit**.
4. **Redrive policy (dead-letter queue)** aufklappen → **Enabled** → ARN von `abo-dlq`.
5. **Save changes**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| FIFO-Topic | die DLQ muss auch **FIFO** sein |
| Mehrere Abos | Schritte 3 bis 5 pro Abo |
| Fehler im Code der Lambda | [DLQ an der Funktion](../lambda/destinations-und-dlq-bei-async.md), nicht hier |
| Meldung, wenn etwas drin liegt | [Alarm](../sqs/alarm-auf-queue-laenge.md) auf `abo-dlq` |

## Prüfen
**Subscriptions** → Abo öffnen → Reiter **Redrive policy (dead-letter queue)**: Dort steht `abo-dlq`.
Echter Test mit einer Test-Queue als Ziel: ihr in der **Access policy** das Recht für SNS wegnehmen, dann senden. Die Nachricht liegt in `abo-dlq`.

## Typische Fehler
- DLQ bleibt leer → ihre Queue Policy fehlt oder ist noch keine Minute alt.
- Es dauert lange → bei Serverfehlern versucht SNS es zuerst weiter, bei Lambda und SQS bis 23 Tage.

## Aufräumen
Am Abo die DLQ ausschalten, dann `abo-dlq` löschen.

## Mehr dazu
[SNS einfach erklärt](einfach-erklaert.md) · [AWS: DLQ einrichten](https://docs.aws.amazon.com/sns/latest/dg/sns-configure-dead-letter-queue.html) · [AWS: Wiederholungen](https://docs.aws.amazon.com/sns/latest/dg/sns-message-delivery-retries.html)
