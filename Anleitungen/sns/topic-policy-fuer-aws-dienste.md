[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Topic Policy: CloudWatch, EventBridge und S3 dürfen veröffentlichen

**Dienst:** SNS · **Stichwörter:** sns, topic policy, access policy, sns:Publish, cloudwatch.amazonaws.com, events.amazonaws.com, s3.amazonaws.com, aws:SourceAccount, set-topic-attributes, AuthorizationError

## Ziel
Die Topic Policy ist die Türliste des Topics: Sie sagt, welcher AWS-Dienst hineinschreiben darf. Hier sind es CloudWatch, EventBridge und ein S3-Bucket.

## Schritte in der Konsole
1. SNS → **Topics** → `betrieb-topic` → **Edit**.
2. **Access policy** aufklappen.
3. Einfügen. Kontonummer, Topic und Bucket anpassen. Nicht gebrauchte Blöcke löschen.
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "CloudWatchAlarme",
         "Effect": "Allow",
         "Principal": { "Service": "cloudwatch.amazonaws.com" },
         "Action": "sns:Publish",
         "Resource": "arn:aws:sns:eu-central-1:111122223333:betrieb-topic",
         "Condition": { "StringEquals": { "aws:SourceAccount": "111122223333" } }
       },
       {
         "Sid": "EventBridgeRegeln",
         "Effect": "Allow",
         "Principal": { "Service": "events.amazonaws.com" },
         "Action": "sns:Publish",
         "Resource": "arn:aws:sns:eu-central-1:111122223333:betrieb-topic"
       },
       {
         "Sid": "S3Bucket",
         "Effect": "Allow",
         "Principal": { "Service": "s3.amazonaws.com" },
         "Action": "sns:Publish",
         "Resource": "arn:aws:sns:eu-central-1:111122223333:betrieb-topic",
         "Condition": {
           "ArnLike": { "aws:SourceArn": "arn:aws:s3:::eingang-111122223333" },
           "StringEquals": { "aws:SourceAccount": "111122223333" }
         }
       }
     ]
   }
   ```
4. **Save changes**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Lambda oder EC2 sendet | keine Topic Policy, sondern `sns:Publish` in der [Rolle](../../Policy/sqs-sns/sns-veroeffentlichen.md) |
| Anderes Konto abonniert | [Abo in anderem Konto](abo-in-anderem-konto.md) |

## Prüfen
Das Ereignis auslösen, z. B. eine Datei in den Bucket laden. Die Nachricht kommt beim Abonnenten an.

## Typische Fehler
- Regel läuft, nichts kommt an → Block für `events.amazonaws.com` fehlt.
- S3 lehnt das Ziel ab → Bucketname oder Konto falsch, oder andere Region.
- Früherer Dienst sendet nicht mehr → die Policy wird ganz ersetzt. Alle Blöcke zusammen eintragen.
- Policy stimmt, trotzdem nichts → Topic ist verschlüsselt. [Key Policy ergänzen](verschluesselung-mit-kms.md).

## Aufräumen
Nicht mehr gebrauchte Blöcke entfernen oder Topic löschen.

## Mehr dazu
[SNS einfach erklärt](einfach-erklaert.md) · [Policy: EventBridge](../../Policy/sqs-sns/sns-topic-policy-eventbridge.md) · [Policy: S3](../../Policy/sqs-sns/sns-topic-policy-s3.md) · [AWS: Beispiele](https://docs.aws.amazon.com/sns/latest/dg/sns-access-policy-use-cases.html)
