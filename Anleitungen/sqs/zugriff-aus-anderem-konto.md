[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Queue aus einem anderen Konto benutzen

**Dienst:** SQS, IAM · **Stichwörter:** sqs, cross-account, anderes konto, queue policy, principal, AccessDenied, sqs:SendMessage, get-queue-url, queue-owner-aws-account-id

## Ziel
Eine Lambda-Funktion in Konto B (`444455556666`) sendet in die Queue `partner-queue` in Konto A (`111122223333`).

**Merke:** Beide Seiten müssen Ja sagen. Die Queue in A erlaubt die Rolle, und die Rolle in B darf senden.

## Schritte in der Konsole
1. Konto B: Lambda → **Create function** → Name `partner-sender`, Runtime Python → **Create function**.
2. **Configuration** → **Permissions** → Rolle anklicken. Die ARN der Rolle kopieren.
3. **Add permissions** → **Create inline policy** → **JSON**, einfügen und speichern:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": "sqs:SendMessage",
         "Resource": "arn:aws:sqs:eu-central-1:111122223333:partner-queue"
       }
     ]
   }
   ```
4. Konto A: SQS → **Create queue** → Name `partner-queue`.
5. **Access policy** auf **Advanced** stellen, einfügen, bei `AWS` die ARN aus Schritt 2 → **Create queue**.
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Principal": { "AWS": "arn:aws:iam::444455556666:role/service-role/partner-sender-role" },
         "Action": "sqs:SendMessage",
         "Resource": "arn:aws:sqs:eu-central-1:111122223333:partner-queue"
       }
     ]
   }
   ```
6. Konto B: diesen Code in die Funktion einfügen → **Deploy** → **Test**.
```python
import boto3

URL = "https://sqs.eu-central-1.amazonaws.com/111122223333/partner-queue"

def lambda_handler(event, context):
    return boto3.client("sqs").send_message(QueueUrl=URL, MessageBody="aus-konto-b")["MessageId"]
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| B soll auch abholen | in beiden Policys `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:GetQueueAttributes` ergänzen |
| Ganzes Konto B darf | `"AWS": "arn:aws:iam::444455556666:root"` |

## Prüfen
Konto A: `partner-queue` → **Send and receive messages** → **Poll for messages**. Dort steht `aus-konto-b`.

## Typische Fehler
- `AccessDenied` → eine der zwei Policys fehlt oder nennt die falsche ARN.
- Policy wird abgelehnt → die Rolle gibt es noch nicht oder die ARN ist falsch.
- Queue nicht gefunden → ganze URL mit der Nummer von Konto A nehmen.
- Queue mit `alias/aws/sqs` verschlüsselt → geht nicht. SSE-SQS oder [eigenen Key](verschluesselung-sse-sqs-und-kms.md) nehmen.

## Aufräumen
Konto A: Queue löschen. Konto B: Funktion, Rolle und Log Group löschen.

## Mehr dazu
[SQS einfach erklärt](einfach-erklaert.md) · [Rolle für anderes Konto](../iam/rolle-fuer-anderes-konto.md) · [AWS: Beispiele für Policys](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-basic-examples-of-sqs-policies.html)
