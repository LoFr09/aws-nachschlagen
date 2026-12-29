[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# SNS und SQS direkt aufrufen, ohne Lambda

**Dienst:** Step Functions, SNS, SQS · **Stichwörter:** step functions, sns publish, sqs sendmessage, arn:aws:states:::sns:publish, arn:aws:states:::sqs:sendMessage, ohne lambda, direkte integration, sns:Publish, sqs:SendMessage, mail senden

## Ziel
Der Ablauf legt eine Bestellung in eine Queue (Warteschlange) und schickt danach eine Mail. Dafür brauchst du keine Lambda.

## Voraussetzungen
- Queue `versand-queue`, Typ **Standard**.
- Topic (Verteiler) `bestell-meldung` mit bestätigter Mail: [Anleitung](../sns/topic-mit-email-abo.md).

## Schritte in der Konsole
1. Step Functions → **State machines** → **Create state machine** → **Create from blank**.
2. Name `melde-ablauf`, Typ **Standard** → **Continue**.
3. Auf **Code** wechseln, alles ersetzen, Kontonummer dreimal prüfen.
4. **Create** → **Confirm**. Die Konsole legt die Rolle mit den Rechten an.

```json
{
  "QueryLanguage": "JSONata",
  "StartAt": "InQueue",
  "States": {
    "InQueue": {
      "Type": "Task",
      "Resource": "arn:aws:states:::sqs:sendMessage",
      "Arguments": {
        "QueueUrl": "https://sqs.eu-central-1.amazonaws.com/111122223333/versand-queue",
        "MessageBody": "{% $states.input %}"
      },
      "Output": "{% $states.input %}",
      "Next": "MailSenden"
    },
    "MailSenden": {
      "Type": "Task",
      "Resource": "arn:aws:states:::sns:publish",
      "Arguments": {
        "TopicArn": "arn:aws:sns:eu-central-1:111122223333:bestell-meldung",
        "Subject": "Neue Bestellung",
        "Message": "{% 'Bestellung ' & $states.input.id & ' ist im Versand.' %}"
      },
      "End": true
    }
  }
}
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Nur Mail | Schritt `InQueue` löschen, `StartAt` auf `MailSenden` |
| FIFO-Queue | in `Arguments` `MessageGroupId` ergänzen |
| In Datenbank speichern | [DynamoDB](dynamodb-direkt-schreiben.md) |

## Prüfen
**Start execution** mit `{"id": "A-100", "menge": 2}`. Die Mail kommt an. In der Queue zeigt **Poll for messages** die Bestellung.

## Typische Fehler
- «not authorized» → der Rolle fehlt `sqs:SendMessage` oder `sns:Publish`, oder die Kontonummer stimmt nicht.
- **Succeeded**, aber keine Mail → Abo nicht bestätigt.
- Zweiter Schritt findet `id` nicht → beim ersten fehlt `"Output": "{% $states.input %}"`.
- Queue oder Topic mit eigenem KMS-Key → Rolle braucht `kms:GenerateDataKey` und `kms:Decrypt`.

## Aufräumen
State Machine, Rolle, Queue und Topic löschen.

## Mehr dazu
[Step Functions einfach erklärt](einfach-erklaert.md) · [Policy: SNS](../../Policy/sqs-sns/sns-veroeffentlichen.md) · [AWS: SNS](https://docs.aws.amazon.com/step-functions/latest/dg/connect-sns.html) · [AWS: SQS](https://docs.aws.amazon.com/step-functions/latest/dg/connect-sqs.html)
