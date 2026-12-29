[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Alarm, wenn die Queue zu voll wird

**Dienst:** SQS, CloudWatch, SNS · **Stichwörter:** sqs, cloudwatch alarm, queue länge, backlog, ApproximateNumberOfMessagesVisible, ApproximateAgeOfOldestMessage, dlq alarm, QueueName, INSUFFICIENT_DATA

## Ziel
Du bekommst eine Mail, wenn mehr als 100 Nachrichten in der Queue warten. Dann kommt der Empfänger nicht nach.

## Voraussetzungen
Ein SNS-Topic mit bestätigter Mail: [Topic mit E-Mail-Abo](../sns/topic-mit-email-abo.md).

## Schritte in der Konsole
1. CloudWatch → **Alarms** → **All alarms** → **Create alarm** → **Select metric**.
2. **SQS** → **Queue Metrics** → `bestellungen-queue` mit `ApproximateNumberOfMessagesVisible` → **Select metric**.
3. Statistic **Maximum**, Period **1 minute**.
4. **Static**, **Greater**, Wert `100`.
5. **Additional configuration** → **Datapoints to alarm** `5` von `5`, fehlende Daten als gut behandeln → **Next**.
6. **In alarm**, dein SNS-Topic wählen → **Next**.
7. Name `bestellungen-queue-voll` → **Next** → **Create alarm**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Etwas liegt in der Dead-Letter Queue | Queue `bestellungen-dlq`, Wert `0`, `1` von `1` |
| Nachrichten warten zu lange | Metrik `ApproximateAgeOfOldestMessage`, Wert in Sekunden |
| Mehr Server statt Mail | [Skalierung nach Queue-Länge](../auto-scaling/skalierung-nach-queue-laenge.md) |

## Prüfen
Schnell testen mit dem Alarm für die Dead-Letter Queue: eine Testnachricht hineinlegen. Nach einigen Minuten steht er auf **In alarm**, und die Mail kommt.

## Typische Fehler
- Alarm bleibt ohne Daten → falsche Queue oder falsche Region.
- Alarm für die DLQ löst nie aus → `NumberOfMessagesSent` zählt verschobene Nachrichten nicht. `ApproximateNumberOfMessagesVisible` nehmen.
- Alarm rot, keine Mail → Abo nicht bestätigt.

## Aufräumen
Alarm löschen, dann Topic und Testqueues.

## Mehr dazu
[SQS einfach erklärt](einfach-erklaert.md) · [Alarm mit SNS](../cloudwatch/alarm-mit-sns.md) · [AWS: Metriken von SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html)
