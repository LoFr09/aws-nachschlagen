[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# SQS

Wofür: Warteschlange für Nachrichten.

**Neu hier oder unbekannte Aufgabe? Zuerst: [SQS einfach erklärt](einfach-erklaert.md)**

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Nachrichten in fester Reihenfolge und ohne Doppelte (FIFO)](aufgaben/reihenfolge-ohne-doppelte.md) | fifo queue, .fifo, reihenfolge, message group id, deduplication id, content based deduplication, genau einmal, doppelte nachricht |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [SQS einfach erklärt](einfach-erklaert.md) | sqs, queue, warteschlange, einfach erklärt, überblick, entkoppeln, decouple, puffer, standard oder fifo, sqs oder sns, unbekannte aufgabe |
| [Alarm, wenn die Queue zu voll wird](alarm-auf-queue-laenge.md) | sqs, cloudwatch alarm, queue länge, backlog, ApproximateNumberOfMessagesVisible, ApproximateAgeOfOldestMessage, dlq alarm, QueueName, INSUFFICIENT_DATA |
| [Nachrichten verzögert zustellen: Delay Queue und Message Timer](delay-queue-und-message-timer.md) | sqs, delay queue, message timer, DelaySeconds, delivery delay, verzögert, später zustellen, 15 minuten, ApproximateNumberOfMessagesDelayed |
| [Nachrichten aus der Dead-Letter Queue zurückschieben (Redrive)](dlq-redrive-zurueckschieben.md) | sqs, dlq, redrive, start dlq redrive, start-message-move-task, list-message-move-tasks, zurückschieben, dead-letter queue leeren, StartMessageMoveTask |
| [Fehlersuche: Nachrichten verschwinden oder kommen doppelt](fehlersuche-nachrichten-verschwinden-oder-doppelt.md) | sqs, fehlersuche, nachricht weg, nachricht verschwindet, doppelt, leere antwort, in flight, retention, duplikat, receive count, queue leer, AccessDenied |
| [FIFO-Queue anlegen: Reihenfolge und keine Duplikate](fifo-queue-anlegen.md) | sqs, fifo, .fifo, reihenfolge, duplikate, message group id, deduplication id, content-based deduplication, exactly-once, MissingParameter |
| [Long Polling einschalten](long-polling-einschalten.md) | sqs, long polling, short polling, ReceiveMessageWaitTimeSeconds, WaitTimeSeconds, receive message wait time, leere antworten, NumberOfEmptyReceives, kosten senken |
| [Message Attributes mitsenden und lesen](message-attributes-verwenden.md) | sqs, message attributes, metadaten, DataType, StringValue, message-attribute-names, messageAttributes, stringValue, attribut fehlt |
| [Bis zu 10 Nachrichten auf einmal senden und löschen](nachrichten-im-batch.md) | sqs, batch, send-message-batch, delete-message-batch, SendMessageBatch, 10 nachrichten, durchsatz, weniger aufrufe, BatchRequestTooLong, TooManyEntriesInBatchRequest |
| [SQS: Nachricht senden, empfangen, löschen und Visibility Timeout](nachrichten-senden-empfangen-loeschen.md) | sqs, send-message, receive-message, delete-message, receipt handle, visibility timeout, long polling, wait time, purge, nachricht löschen, queue leeren, change-message-visibility |
| [Python-Worker auf EC2, der eine Queue abarbeitet](python-worker-auf-ec2.md) | sqs, ec2, worker, python, boto3, systemd, user data, consumer, instance profile, long polling, Unable to locate credentials |
| [Standard-Queue mit Dead-Letter Queue (maxReceiveCount)](queue-mit-dead-letter-queue.md) | sqs, queue, standard queue, dead-letter queue, dlq, redrive policy, maxReceiveCount, deadLetterTargetArn, redrive, kaputte nachricht, retention |
| [Queue Policy: SNS und S3 dürfen senden](queue-policy-fuer-sns-und-s3.md) | sqs, queue policy, access policy, sqs:SendMessage, aws:SourceArn, aws:SourceAccount, s3 event notification, sns subscription, Unable to validate the following destination configurations |
| [Queue verschlüsseln: SSE-SQS und SSE-KMS](verschluesselung-sse-sqs-und-kms.md) | sqs, verschlüsselung, encryption, sse-sqs, sse-kms, kms key, KmsMasterKeyId, SqsManagedSseEnabled, KMS.AccessDeniedException, kms:GenerateDataKey, kms:Decrypt, alias/aws/sqs |
| [Visibility Timeout richtig setzen](visibility-timeout-richtig-setzen.md) | sqs, visibility timeout, doppelt verarbeitet, change-message-visibility, in flight, VisibilityTimeout, lambda timeout sechsfach, nachricht verlängern, freigeben |
| [Queue aus einem anderen Konto benutzen](zugriff-aus-anderem-konto.md) | sqs, cross-account, anderes konto, queue policy, principal, AccessDenied, sqs:SendMessage, get-queue-url, queue-owner-aws-account-id |
