[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# EventBridge und Scheduler

Wofür: auf Ereignisse oder Zeiten reagieren.

**Neu hier oder unbekannte Aufgabe? Zuerst: [EventBridge und Scheduler einfach erklärt](einfach-erklaert.md)**

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Mail bekommen, wenn eine EC2-Instanz stoppt](aufgaben/mail-wenn-instanz-stoppt.md) | event pattern, ereignismuster, ec2 instance state-change notification, stopped, terminated, sns, regel, rule, benachrichtigung |
| [Funktion zu einer festen Zeit starten (EventBridge Scheduler)](aufgaben/zeitplan-mit-scheduler.md) | eventbridge scheduler, zeitplan, schedule, einmalig, at, cron, rate, zeitzone, europe/zurich, scheduler.amazonaws.com, flexible time window |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [EventBridge einfach erklärt](einfach-erklaert.md) | eventbridge, einfach erklärt, überblick, ereignis, event, regel, zeitplan, scheduler, automatisch reagieren, serverless, unbekannte aufgabe |
| [Webhook aufrufen mit einer API Destination](api-destination-webhook.md) | eventbridge, api destination, webhook, http endpunkt, connection, api key, x-api-key, events:InvokeApiDestination, externer dienst, post, slack, https aufrufen |
| [Events archivieren und nochmals abspielen](archiv-und-replay.md) | eventbridge, archive, archiv, replay, nochmals abspielen, wiederholen, start-replay, create-archive, replay-name, retention, events verloren |
| [EC2 abends stoppen und morgens starten, ohne Lambda](ec2-abends-stoppen-morgens-starten.md) | eventbridge scheduler, ec2 stoppen, ec2 starten, stopinstances, startinstances, kosten sparen, feierabend, cron, universal target, aws-sdk:ec2:stopInstances, automatisch ausschalten |
| [Eigenen Event Bus anlegen und Events senden](eigener-event-bus-und-events-senden.md) | eventbridge, event bus, custom event bus, eigener bus, put-events, event senden, source, detail-type, detail, regel auf bus, event-bus-name, FailedEntryCount, custom event |
| [Event Pattern: alle Filter zum Abschreiben](event-pattern-filter-varianten.md) | eventbridge, event pattern, filter, prefix, suffix, anything-but, numeric, exists, wildcard, equals-ignore-case, cidr, or, oder, und, test-event-pattern, InvalidEventPatternException |
| [Events in ein anderes Konto oder eine andere Region schicken](events-in-anderes-konto-oder-region.md) | eventbridge, cross account, cross region, anderes konto, andere region, event bus policy, put-permission, events:PutEvents, zentraler bus, AccessDeniedException |
| [Fehlersuche: Regel löst nicht aus](fehlersuche-regel-loest-nicht-aus.md) | eventbridge, fehlersuche, regel löst nicht aus, rule not triggered, failedinvocations, matchedevents, triggeredrules, target wird nicht aufgerufen, event kommt nicht an, disabled, test-event-pattern |
| [Lesbare Nachricht statt JSON mit dem Input Transformer](input-transformer-lesbare-nachricht.md) | eventbridge, input transformer, inputpathsmap, inputtemplate, lesbare mail, nachricht umformen, text statt json, put-targets, sns |
| [Pipe: von SQS zu Step Functions](pipes-von-sqs-zu-step-functions.md) | eventbridge pipes, pipe, sqs, step functions, fire_and_forget, create-pipe, pipes.amazonaws.com, queue startet workflow, ohne lambda, filter |
| [Regel mit Dead-Letter-Queue und Retry](regel-mit-dlq-und-retry.md) | eventbridge, dlq, dead letter queue, retry, wiederholen, maximumretryattempts, maximumeventageinseconds, NO_PERMISSIONS, verlorene events, failedinvocations, zustellung fehlgeschlagen |
| [EventBridge-Regel mit Event Pattern (Beispiel: S3-Upload an SQS)](regel-mit-event-pattern.md) | eventbridge, regel, rule, event pattern, ereignismuster, s3 object created, aws.s3, detail-type, put-rule, put-targets, test-event-pattern, queue policy, eventbridge auf bucket aktivieren |
| [EventBridge: Zeitplan anlegen (Regel oder Scheduler)](regel-mit-zeitplan.md) | eventbridge, zeitplan, schedule, cron, rate, scheduled rule, eventbridge scheduler, put-rule, put-targets, create-schedule, täglich, alle 5 minuten, utc, zeitzone |
| [Regel schreibt Events in CloudWatch Logs](regel-schreibt-in-cloudwatch-logs.md) | eventbridge, cloudwatch logs, log group, events mitschreiben, debug, put-resource-policy, resource policy, /aws/events, ec2 state change, events ansehen |
| [S3: Mail bei Hochladen und Löschen über EventBridge](s3-events-ueber-eventbridge.md) | eventbridge, s3, object created, object deleted, upload, löschen, hochladen, event notification, eventbridgeconfiguration, mail, sns, prefix, suffix, dateigrösse |
| [Einmal zu einer bestimmten Zeit ausführen, mit Zeitzone](scheduler-einmal-mit-zeitzone.md) | eventbridge scheduler, einmalig, one-time schedule, at, zeitzone, europe/zurich, action-after-completion, delete, erinnerung, sommerzeit, scheduler.amazonaws.com |
