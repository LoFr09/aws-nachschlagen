[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# EventBridge und Scheduler

Wofür: auf Ereignisse oder Zeiten reagieren.

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Mail bekommen, wenn eine EC2-Instanz stoppt](aufgaben/mail-wenn-instanz-stoppt.md) | event pattern, ereignismuster, ec2 instance state-change notification, stopped, terminated, sns, regel, rule, benachrichtigung |
| [Funktion zu einer festen Zeit starten (EventBridge Scheduler)](aufgaben/zeitplan-mit-scheduler.md) | eventbridge scheduler, zeitplan, schedule, einmalig, at, cron, rate, zeitzone, europe/zurich, scheduler.amazonaws.com, flexible time window |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [Eigener Event Bus, Regel darauf und Event per CLI senden](eigener-event-bus-und-events-senden.md) | eventbridge, event bus, custom event bus, eigener bus, put-events, event senden, source, detail-type, detail, regel auf bus, event-bus-name, FailedEntryCount, custom event |
| [EventBridge-Regel mit Event Pattern (Beispiel: S3-Upload an SQS)](regel-mit-event-pattern.md) | eventbridge, regel, rule, event pattern, ereignismuster, s3 object created, aws.s3, detail-type, put-rule, put-targets, test-event-pattern, queue policy, eventbridge auf bucket aktivieren |
| [EventBridge: Zeitplan anlegen (Regel oder Scheduler)](regel-mit-zeitplan.md) | eventbridge, zeitplan, schedule, cron, rate, scheduled rule, eventbridge scheduler, put-rule, put-targets, create-schedule, täglich, alle 5 minuten, utc, zeitzone |
