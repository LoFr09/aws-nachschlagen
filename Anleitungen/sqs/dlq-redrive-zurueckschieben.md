[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Nachrichten aus der Dead-Letter Queue zurückschieben (Redrive)

**Dienst:** SQS · **Stichwörter:** sqs, dlq, redrive, start dlq redrive, start-message-move-task, list-message-move-tasks, zurückschieben, dead-letter queue leeren, StartMessageMoveTask

## Ziel
In der Dead-Letter Queue (DLQ) liegen Nachrichten, die mehrmals gescheitert sind. Ist der Fehler behoben, schiebst du sie zurück in die Haupt-Queue. Das heisst Redrive.

## Voraussetzungen
Zuerst die Ursache beheben. Sonst landen die Nachrichten gleich wieder in der DLQ.

## Schritte in der Konsole
1. SQS → `bestellungen-dlq` öffnen. Das ist die DLQ, nicht die Haupt-Queue.
2. **Start DLQ redrive**.
3. **Redrive to source queue(s)** wählen.
4. **System optimized** lassen.
5. **Redrive messages**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Empfänger ist langsam | in Schritt 4 **Custom max velocity** |
| In eine andere Queue schieben | in Schritt 3 das eigene Ziel wählen |
| Laufenden Vorgang stoppen | **Cancel DLQ redrive** |

Fehlen dir Rechte? Diese Policy braucht dein Benutzer oder deine Rolle:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "sqs:StartMessageMoveTask", "sqs:CancelMessageMoveTask", "sqs:ListMessageMoveTasks",
        "sqs:ReceiveMessage", "sqs:DeleteMessage", "sqs:GetQueueAttributes",
        "sqs:ListDeadLetterSourceQueues"
      ],
      "Resource": "arn:aws:sqs:eu-central-1:111122223333:bestellungen-dlq"
    },
    {
      "Effect": "Allow",
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:eu-central-1:111122223333:bestellungen-queue"
    }
  ]
}
```

## Prüfen
In der DLQ sind 0 Nachrichten. In der Haupt-Queue zeigt **Poll for messages** sie wieder, oder der Empfänger hat sie verarbeitet.

## Typische Fehler
- Redrive startet nicht → die Queue ist keine DLQ einer SQS-Queue. Bei DLQs von SNS oder Lambda die Nachrichten selbst neu senden.
- Redrive scheitert → Rechte oben prüfen. Bei eigenem KMS-Key auch `kms:Decrypt` und `kms:GenerateDataKey`.
- Sofort wieder in der DLQ → Ursache nicht behoben oder **Maximum receives** zu tief.

## Aufräumen
Nichts, es wurde nichts angelegt.

## Mehr dazu
[SQS einfach erklärt](einfach-erklaert.md) · [Queue mit DLQ](queue-mit-dead-letter-queue.md) · [Alarm auf die DLQ](alarm-auf-queue-laenge.md) · [AWS: DLQ-Redrive](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-configure-dead-letter-queue-redrive.html)
