[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlersuche: Nachrichten verschwinden oder kommen doppelt

**Dienst:** SQS · **Stichwörter:** sqs, fehlersuche, nachricht weg, nachricht verschwindet, doppelt, leere antwort, in flight, retention, duplikat, receive count, queue leer, AccessDenied

## Ziel
Herausfinden, warum Nachrichten fehlen oder mehrfach verarbeitet werden.

## Voraussetzungen
Name der Queue. Setze ihn hier ein:
```bash
QUEUE=bestellungen-queue
QUEUE_URL=$(aws sqs get-queue-url --queue-name $QUEUE --query QueueUrl --output text)
```

## Der Reihe nach prüfen
**1. Alle Einstellungen und Zähler ansehen**
```bash
aws sqs get-queue-attributes --queue-url "$QUEUE_URL" --attribute-names All
```

| Zähler grösser als 0 | Bedeutung |
|---|---|
| `ApproximateNumberOfMessages` | liegt bereit, der Empfänger holt nicht ab |
| `ApproximateNumberOfMessagesNotVisible` | jemand hat sie geholt, aber noch nicht gelöscht |
| `ApproximateNumberOfMessagesDelayed` | wartet noch auf `DelaySeconds` |

**2. Alles 0: Kam die Nachricht je an?**
```bash
aws cloudwatch get-metric-statistics --namespace AWS/SQS \
  --metric-name NumberOfMessagesSent --dimensions Name=QueueName,Value=$QUEUE \
  --start-time "$(date -u -d '3 hours ago' +%FT%TZ)" --end-time "$(date -u +%FT%TZ)" \
  --period 300 --statistics Sum --query 'sort_by(Datapoints,&Timestamp)[].[Timestamp,Sum]' --output table
```
Keine Werte → der Sender ist schuld: Queue Policy, IAM-Rechte, KMS-Rechte oder falsche Region.

**3. Holt ein anderer Empfänger sie ab?** Lambda-Trigger suchen:
```bash
QUEUE_ARN=$(aws sqs get-queue-attributes --queue-url "$QUEUE_URL" \
  --attribute-names QueueArn --query Attributes.QueueArn --output text)
aws lambda list-event-source-mappings --event-source-arn "$QUEUE_ARN" \
  --query 'EventSourceMappings[].[FunctionArn,State]' --output table
```
Steht dort eine Funktion mit `Enabled`, nimmt sie die Nachrichten weg.

**4. Liegt sie in der Dead-Letter Queue?** In der Ausgabe von Punkt 1 `RedrivePolicy` lesen, dann diese DLQ ansehen. Auch jedes Ansehen in der Konsole zählt als Versuch.

**5. Ist sie abgelaufen?** `MessageRetentionPeriod` aus Punkt 1 prüfen (Standard 345600 Sekunden = 4 Tage). Längstens 14 Tage:
```bash
aws sqs set-queue-attributes --queue-url "$QUEUE_URL" --attributes MessageRetentionPeriod=1209600
```

**6. Antwort manchmal leer?** Mit Long Polling abfragen:
```bash
aws sqs receive-message --queue-url "$QUEUE_URL" --wait-time-seconds 20 \
  --message-system-attribute-names ApproximateReceiveCount
```

**7. Kommt sie doppelt?** `ApproximateReceiveCount` aus Punkt 6 ist grösser als 1:
- Der Empfänger löscht nicht → `delete-message` nach der Verarbeitung einbauen.
- Verarbeitung dauert länger als `VisibilityTimeout` → [Timeout erhöhen](visibility-timeout-richtig-setzen.md).

**8. Doppelt, obwohl der Zähler 1 ist?** Der Sender schickt zweimal → [FIFO-Queue](fifo-queue-anlegen.md) nehmen oder doppelte Aufträge im Empfänger erkennen.

## Prüfen, ob es geht
```bash
aws sqs send-message --queue-url "$QUEUE_URL" --message-body "test-1"
sleep 60
aws sqs get-queue-attributes --queue-url "$QUEUE_URL" \
  --attribute-names ApproximateNumberOfMessages ApproximateNumberOfMessagesNotVisible
```
Erwartet: beide Werte `0`, und `test-1` steht genau einmal im Log des Empfängers.

## Typische Fehler
- FIFO-Queue liefert nichts mehr → eine Nachricht der Gruppe ist noch in Bearbeitung → löschen oder Timeout abwarten.
- Alles auf einmal weg → jemand hat **Purge** ausgelöst → nicht wiederherstellbar.

## Aufräumen
Nichts. Die Testnachricht löscht der Empfänger.

## Mehr dazu
- [AWS: Nachrichten kommen nicht zurück](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/troubleshooting-messages-not-returned-ReceiveMessage.html)
- [AWS: AccessDenied bei SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/troubleshooting-access-denied.html)
- [Queue mit Dead-Letter Queue](queue-mit-dead-letter-queue.md)
