[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Queue Policy: SNS und S3 dürfen senden

**Dienst:** SQS, SNS, S3 · **Stichwörter:** sqs, queue policy, access policy, sqs:SendMessage, aws:SourceArn, aws:SourceAccount, s3 event notification, sns subscription, Unable to validate the following destination configurations

## Ziel
Die Queue Policy ist die Türliste der Queue: Sie sagt, wer hineinschreiben darf. Hier dürfen genau ein SNS-Topic und ein S3-Bucket.

## Voraussetzungen
Queue `eingang-queue`, Topic `eingang-topic` und dein Bucket bestehen, alle in derselben Region.

## Schritte in der Konsole
1. SQS → `eingang-queue` → **Edit**.
2. Bei **Access policy** diesen Text einfügen. Kontonummer und Bucketnamen anpassen.
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "SnsDarfSenden",
         "Effect": "Allow",
         "Principal": { "Service": "sns.amazonaws.com" },
         "Action": "sqs:SendMessage",
         "Resource": "arn:aws:sqs:eu-central-1:111122223333:eingang-queue",
         "Condition": {
           "ArnEquals": { "aws:SourceArn": "arn:aws:sns:eu-central-1:111122223333:eingang-topic" }
         }
       },
       {
         "Sid": "S3DarfSenden",
         "Effect": "Allow",
         "Principal": { "Service": "s3.amazonaws.com" },
         "Action": "sqs:SendMessage",
         "Resource": "arn:aws:sqs:eu-central-1:111122223333:eingang-queue",
         "Condition": {
           "ArnLike": { "aws:SourceArn": "arn:aws:s3:::eingang-111122223333" },
           "StringEquals": { "aws:SourceAccount": "111122223333" }
         }
       }
     ]
   }
   ```
3. **Save**. Eine Minute warten.
4. SNS → Topic → **Create subscription** → Protocol **Amazon SQS** → ARN der Queue → **Create subscription**.
5. S3 → Bucket → **Properties** → **Event notifications** → **Create event notification**.
6. Name eingeben, **All object create events**, Destination **SQS queue** → `eingang-queue` → **Save changes**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Nur SNS oder nur S3 | den anderen Block weglassen |
| EventBridge schreibt | `events.amazonaws.com` und ARN der Regel |
| Anderes Konto schreibt | [Zugriff aus anderem Konto](zugriff-aus-anderem-konto.md) |

## Prüfen
Topic → **Publish message**, Datei in den Bucket laden. In der Queue **Poll for messages**: Beides kommt an, dazu ein `s3:TestEvent`.

## Typische Fehler
- `Unable to validate the following destination configurations` → S3 darf nicht senden. ARN prüfen, eine Minute warten, Schritt 5 wiederholen.
- Queue bleibt leer → in `aws:SourceArn` steht ein anderes Topic.
- Frühere Regel fehlt → alle Blöcke müssen in derselben Policy stehen.
- Queue mit eigenem Key → [Key Policy ergänzen](verschluesselung-sse-sqs-und-kms.md).

## Aufräumen
Event notification am Bucket löschen, dann Abo, Topic und Queue.

## Mehr dazu
[SQS einfach erklärt](einfach-erklaert.md) · [Fan-out](../sns/fanout-an-zwei-queues.md) · [AWS: Rechte für S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/grant-destinations-permissions-to-s3.html)
