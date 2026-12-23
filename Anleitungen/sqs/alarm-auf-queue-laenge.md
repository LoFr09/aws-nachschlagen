[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Alarm, wenn die Queue zu voll wird

**Dienst:** SQS, CloudWatch, SNS · **Stichwörter:** sqs, cloudwatch alarm, queue länge, backlog, ApproximateNumberOfMessagesVisible, ApproximateAgeOfOldestMessage, dlq alarm, QueueName, INSUFFICIENT_DATA

## Ziel
Eine Mail kommt, wenn mehr als 100 Nachrichten warten oder etwas in der Dead-Letter Queue liegt.

## Voraussetzungen
Zugriff auf das Postfach, das den Alarm bekommt. Bestehende Queues: Schritt 1 weglassen, Namen anpassen.

## Schritte in der Konsole
1. CloudWatch → **Alarms** → **All alarms** → **Create alarm** → **Select metric**.
2. **SQS** → **Queue Metrics** → `bestellungen-queue` mit `ApproximateNumberOfMessagesVisible` → **Select metric**.
3. Statistic **Maximum**, Period **1 minute**.
4. **Static**, **Greater**, Wert `100`.
5. **Additional configuration** → **Datapoints to alarm** `5` von `5`, fehlende Daten als gut behandeln → **Next**.
6. **In alarm**, SNS-Topic wählen → **Next**.
7. Name `bestellungen-queue-voll` → **Next** → **Create alarm**.
8. Für `bestellungen-dlq` wiederholen mit Wert `0` und `1` von `1`.

## Schritte mit der CLI
```bash
# 1. Queues anlegen
QUEUE_URL=$(aws sqs create-queue --queue-name bestellungen-queue --query QueueUrl --output text)
DLQ_URL=$(aws sqs create-queue --queue-name bestellungen-dlq --query QueueUrl --output text)

# 2. Topic mit Mail-Abo, danach Link in der Mail anklicken
TOPIC_ARN=$(aws sns create-topic --name queue-alarm --query TopicArn --output text)
aws sns subscribe --topic-arn "$TOPIC_ARN" --protocol email \
  --notification-endpoint ops@example.com

# 3. Alarm: mehr als 100 wartend, 5 Minuten lang
aws cloudwatch put-metric-alarm --alarm-name bestellungen-queue-voll \
  --namespace AWS/SQS --metric-name ApproximateNumberOfMessagesVisible \
  --dimensions Name=QueueName,Value=bestellungen-queue \
  --statistic Maximum --period 60 --evaluation-periods 5 \
  --threshold 100 --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching --alarm-actions "$TOPIC_ARN"

# 4. Alarm: etwas liegt in der DLQ
aws cloudwatch put-metric-alarm --alarm-name bestellungen-dlq-nicht-leer \
  --namespace AWS/SQS --metric-name ApproximateNumberOfMessagesVisible \
  --dimensions Name=QueueName,Value=bestellungen-dlq \
  --statistic Maximum --period 60 --evaluation-periods 1 \
  --threshold 0 --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching --alarm-actions "$TOPIC_ARN"
```

## Prüfen, ob es geht
```bash
aws sqs send-message --queue-url "$DLQ_URL" --message-body test
sleep 180
aws cloudwatch describe-alarms --alarm-names bestellungen-dlq-nicht-leer \
  --query 'MetricAlarms[0].StateValue' --output text
```
Erwartet: `ALARM` und eine Mail. Die Metrik braucht einige Minuten, bei `OK` nochmals abfragen.

## Typische Fehler
- Alarm bleibt ohne Daten → Queue-Name in `--dimensions` falsch oder andere Region.
- DLQ-Alarm mit `NumberOfMessagesSent` löst nie aus → automatisch verschobene Nachrichten zählen dort nicht → `ApproximateNumberOfMessagesVisible` nehmen.
- Alarm steht auf `ALARM`, keine Mail → Abo nicht bestätigt.

## Aufräumen
```bash
aws cloudwatch delete-alarms --alarm-names bestellungen-queue-voll bestellungen-dlq-nicht-leer
aws sns delete-topic --topic-arn "$TOPIC_ARN"
aws sqs delete-queue --queue-url "$QUEUE_URL"
aws sqs delete-queue --queue-url "$DLQ_URL"
```

## Mehr dazu
- [AWS: CloudWatch-Metriken von SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html)
- [Alarm mit SNS](../cloudwatch/alarm-mit-sns.md)
- [Skalierung nach Queue-Länge](../auto-scaling/skalierung-nach-queue-laenge.md)
