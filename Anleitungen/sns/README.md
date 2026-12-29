[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# SNS

Wofür: Nachrichten an viele verteilen.

**Neu hier oder unbekannte Aufgabe? Zuerst: [SNS einfach erklärt](einfach-erklaert.md)**

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Jeder Empfänger bekommt nur seine Nachrichten](aufgaben/nur-bestimmte-nachrichten-zustellen.md) | filter policy, filterrichtlinie, message attributes, messagebody, abonnement, sqs, fanout, bestellung, retoure |
| [CPU-Alarm, der eine Mail schickt und eine Instanz dazunimmt](../ablaeufe/alarm-mit-mail-und-skalierung.md) | cloudwatch alarm, cpuutilization, autoscalinggroupname, sns, mail, email, pendingconfirmation, einfache skalierung, simple scaling, plus eine instanz, alarm testen, set-alarm-state, period 300 |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [SNS einfach erklärt](einfach-erklaert.md) | sns, topic, verteiler, einfach erklärt, überblick, benachrichtigung, publish subscribe, pub/sub, fan-out, mail, sms, sns oder sqs, unbekannte aufgabe |
| [Queue in anderem Konto an ein Topic hängen](abo-in-anderem-konto.md) | sns, sqs, cross-account, anderes konto, sns:Subscribe, topic policy, PendingConfirmation, AuthorizationError, abo fremdes konto |
| [Dead-Letter Queue für ein SNS-Abo](dlq-fuer-ein-abo.md) | sns, dlq, dead-letter queue, abo, redrive policy, RedrivePolicy, deadLetterTargetArn, zustellung fehlgeschlagen, NumberOfNotificationsFailed |
| [SNS Fan-out: ein Topic an zwei SQS-Queues](fanout-an-zwei-queues.md) | sns, sqs, fan-out, fanout, topic an queue, subscription sqs, queue policy, sqs:SendMessage, aws:SourceArn, raw message delivery, zwei queues, publish |
| [Fehlersuche: Mail oder Nachricht von SNS kommt nicht an](fehlersuche-mail-oder-nachricht-kommt-nicht.md) | sns, fehlersuche, mail kommt nicht, PendingConfirmation, alarm ohne mail, NumberOfNotificationsFailed, NumberOfNotificationsFilteredOut, queue leer, lambda startet nicht, kms, AuthorizationError |
| [FIFO-Topic mit FIFO-Queue](fifo-topic-mit-fifo-queue.md) | sns, sqs, fifo topic, .fifo, reihenfolge, message group id, deduplication, FifoTopic, ContentBasedDeduplication, InvalidParameter |
| [Filter Policy: Abo bekommt nur passende Nachrichten](filter-policy-auf-nachrichteninhalt.md) | sns, filter policy, FilterPolicy, FilterPolicyScope, MessageBody, MessageAttributes, nachricht filtern, numeric, NumberOfNotificationsFilteredOut |
| [HTTPS-Endpunkt an ein SNS-Topic hängen](https-endpunkt-abonnieren.md) | sns, https, webhook, endpoint, SubscriptionConfirmation, SubscribeURL, PendingConfirmation, confirm-subscription, function url, x-amz-sns-message-type |
| [Lambda startet bei jeder SNS-Nachricht](lambda-als-abonnent.md) | sns, lambda, trigger, abo, subscription, protocol lambda, add-permission, lambda:InvokeFunction, sns.amazonaws.com, resource policy |
| [Pro Protokoll einen anderen Text senden](nachricht-pro-protokoll-anders.md) | sns, message-structure json, message structure, default, sms kurz, email lang, sqs json, verschiedene texte, InvalidParameter, No default entry in JSON message body |
| [Raw Message Delivery: nur der reine Text kommt an](raw-message-delivery.md) | sns, raw message delivery, RawMessageDelivery, json hülle, envelope, Message feld, sqs body, KeyError, message attributes |
| [SMS senden und SMS-Sandbox](sms-senden-und-sandbox.md) | sns, sms, sandbox, telefonnummer, otp, verify phone number, E.164, transactional, promotional, spend limit, create-sms-sandbox-phone-number |
| [SNS-Topic mit E-Mail-Abo anlegen](topic-mit-email-abo.md) | sns, topic, subscription, abo, e-mail, email, benachrichtigung, publish, pending confirmation, bestätigen, alarm benachrichtigung, notification |
| [Topic Policy: CloudWatch, EventBridge und S3 dürfen veröffentlichen](topic-policy-fuer-aws-dienste.md) | sns, topic policy, access policy, sns:Publish, cloudwatch.amazonaws.com, events.amazonaws.com, s3.amazonaws.com, aws:SourceAccount, set-topic-attributes, AuthorizationError |
| [SNS-Topic mit KMS verschlüsseln](verschluesselung-mit-kms.md) | sns, kms, verschlüsselung, encryption, sse, KmsMasterKeyId, alias/aws/sns, KMSAccessDeniedException, kms:GenerateDataKey, alarm kommt nicht an |
| [SNS-Zustellungen in CloudWatch Logs protokollieren](zustellung-protokollieren.md) | sns, delivery status logging, zustellung protokollieren, SQSSuccessFeedbackRoleArn, SQSFailureFeedbackRoleArn, SuccessFeedbackSampleRate, log group sns, providerResponse |
