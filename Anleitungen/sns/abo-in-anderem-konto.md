[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Queue in anderem Konto an ein Topic hängen

**Dienst:** SNS, SQS · **Stichwörter:** sns, sqs, cross-account, anderes konto, sns:Subscribe, topic policy, PendingConfirmation, AuthorizationError, abo fremdes konto

## Ziel
Das Topic `news-topic` in Konto A (`111122223333`) liefert in die Queue `news-queue` in Konto B (`444455556666`).

**Merke:** Konto B legt das Abo an. Dann ist es sofort bestätigt.

## Voraussetzungen
Topic in A und Queue in B bestehen, beide in `eu-central-1`.

## Schritte in der Konsole
1. Konto A: SNS → `news-topic` → **Edit** → **Access policy**. Diesen Block bei `Statement` ergänzen → **Save changes**.
   ```json
   {
     "Sid": "KontoBDarfAbonnieren",
     "Effect": "Allow",
     "Principal": { "AWS": "arn:aws:iam::444455556666:root" },
     "Action": "sns:Subscribe",
     "Resource": "arn:aws:sns:eu-central-1:111122223333:news-topic"
   }
   ```
2. Konto B: SQS → `news-queue` → **Edit** → **Access policy**. Diesen Block bei `Statement` ergänzen → **Save**.
   ```json
   {
     "Sid": "TopicDarfSenden",
     "Effect": "Allow",
     "Principal": { "Service": "sns.amazonaws.com" },
     "Action": "sqs:SendMessage",
     "Resource": "arn:aws:sqs:eu-central-1:444455556666:news-queue",
     "Condition": {
       "ArnEquals": { "aws:SourceArn": "arn:aws:sns:eu-central-1:111122223333:news-topic" }
     }
   }
   ```
3. Konto B: in der Queue **Subscribe to Amazon SNS topic**.
4. **Enter Amazon SNS topic ARN** → ARN aus Konto A → **Save**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Konto B soll senden statt abonnieren | in Schritt 1 `sns:Publish`, dazu `sns:Publish` in der Rolle in B. Schritte 2 bis 4 weglassen. |
| Queue direkt benutzen, ohne SNS | [Queue in anderem Konto](../sqs/zugriff-aus-anderem-konto.md) |

## Prüfen
Konto A: Topic → **Publish message**. Konto B: Queue → **Poll for messages** zeigt die Nachricht.

## Typische Fehler
- `AuthorizationError` → Block in A fehlt, oder dein Benutzer in B hat kein `sns:Subscribe`.
- **Pending confirmation** → Konto A hat abonniert. Abo löschen und aus B anlegen.
- Abo bestätigt, Queue leer → ARN des Topics in der Queue Policy prüfen, eine Minute warten.
- Queue mit eigenem KMS-Key → Key Policy muss `sns.amazonaws.com` erlauben.

## Aufräumen
Konto B: Abo und Queue löschen. Konto A: Topic löschen.

## Mehr dazu
[SNS einfach erklärt](einfach-erklaert.md) · [AWS: SNS an SQS in anderem Konto](https://docs.aws.amazon.com/sns/latest/dg/sns-send-message-to-sqs-cross-account.html)
