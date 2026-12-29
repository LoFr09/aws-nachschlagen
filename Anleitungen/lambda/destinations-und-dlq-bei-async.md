[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Fehlgeschlagene asynchrone Aufrufe auffangen (Destination oder DLQ)

**Dienst:** Lambda, SQS · **Stichwörter:** lambda, destination, on failure, on success, dead-letter queue, dlq, asynchron, invocation-type event, retry, put-function-event-invoke-config, sqs:SendMessage, RetriesExhausted, DestinationDeliveryFailures

## Ziel
Asynchron heisst: Der Aufrufer wartet nicht auf die Antwort (S3, SNS, EventBridge). Scheitert so ein Aufruf, landet er in der Queue `lambda-fehler`.

## Voraussetzungen
[Funktion `report-schreiber`](funktion-mit-eigener-rolle-erstellen.md). Bei einem SQS-Trigger gehört die DLQ (Queue für Fehler) an die Queue: [Queue mit DLQ](../sqs/queue-mit-dead-letter-queue.md).

## Schritte in der Konsole
1. SQS → **Create queue** → **Standard**, Name `lambda-fehler` → **Create queue**. ARN (eindeutige Adresse) kopieren.
2. Rolle der Funktion in IAM öffnen → **Add permissions** → **Create inline policy** → **JSON**:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:eu-central-1:111122223333:lambda-fehler"
    }
  ]
}
```

3. **Next** → Name `fehler-queue` → **Create policy**.
4. Lambda → `report-schreiber` → **Add destination**.
5. Source **Asynchronous invocation**, Condition **On failure**.
6. Destination type **SQS queue** → `lambda-fehler` → **Save**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| «DLQ an der Funktion» | statt 4 bis 6: **Configuration** → **Asynchronous invocation** → **Edit** → **Dead-letter queue service** |
| Auch Erfolge melden | zweite Destination, **On success** |
| Mail bei Fehler | SNS-Topic als Ziel, Recht `sns:Publish` |
| Keine Wiederholung | dort **Retry attempts** `0` |

## Prüfen
Tab **Test** ruft nicht asynchron auf. Darum `raise ValueError("Test")` in den Code schreiben und in der CloudShell (Terminal in der Konsole) eingeben:

```bash
aws lambda invoke --function-name report-schreiber --invocation-type Event antwort.json
```

Nach einigen Minuten liegt eine Nachricht in der Queue. Code zurücksetzen.

## Typische Fehler
- Queue bleibt leer → Recht aus Schritt 2 fehlt.
- FIFO-Queue geht nicht → Standard nehmen.
- Queue mit eigenem KMS-Key → `kms:GenerateDataKey` und `kms:Decrypt` in Rolle und Key Policy.

## Aufräumen
Destination löschen, Policy `fehler-queue`, dann die Queue.

## Mehr dazu
[Lambda einfach erklärt](einfach-erklaert.md) · [AWS: Destinations und DLQ](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-retain-records.html) · [AWS: Wiederholungen](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-configuring.html)
