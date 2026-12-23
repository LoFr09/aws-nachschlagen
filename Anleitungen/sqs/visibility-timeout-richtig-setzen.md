[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Visibility Timeout richtig setzen

**Dienst:** SQS · **Stichwörter:** sqs, visibility timeout, doppelt verarbeitet, change-message-visibility, in flight, VisibilityTimeout, lambda timeout sechsfach, nachricht verlängern, freigeben

## Ziel
Eine Nachricht bleibt so lange versteckt, bis sie fertig verarbeitet ist. So bearbeitet sie kein zweiter Worker.

## Voraussetzungen
Du kennst die längste Verarbeitungszeit. Wähle danach:

| Empfänger | Visibility Timeout |
|---|---|
| Eigener Worker | mindestens die längste Verarbeitungszeit |
| Lambda | mindestens 6 × Timeout der Funktion |

Standard ist 30 Sekunden, Maximum 12 Stunden.

## Schritte in der Konsole
1. SQS → Queue wählen → **Edit**.
2. **Visibility timeout** setzen, z. B. `3` Minuten für eine Lambda mit 30 Sekunden Timeout.
3. **Save**.

## Schritte mit der CLI
```bash
# 1. Queue anlegen (bestehende Queue: nur Schritt 2 mit deren URL)
QUEUE_URL=$(aws sqs create-queue --queue-name bestellungen-queue \
  --query QueueUrl --output text)

# 2. Timeout für die ganze Queue setzen
aws sqs set-queue-attributes --queue-url "$QUEUE_URL" \
  --attributes VisibilityTimeout=180

# 3. Testnachricht senden und empfangen
aws sqs send-message --queue-url "$QUEUE_URL" --message-body test
HANDLE=$(aws sqs receive-message --queue-url "$QUEUE_URL" --wait-time-seconds 10 \
  --query 'Messages[0].ReceiptHandle' --output text)

# 4. Diese eine Nachricht länger versteckt halten (600 s ab jetzt)
aws sqs change-message-visibility --queue-url "$QUEUE_URL" \
  --receipt-handle "$HANDLE" --visibility-timeout 600

# 5. Oder sofort wieder freigeben
aws sqs change-message-visibility --queue-url "$QUEUE_URL" \
  --receipt-handle "$HANDLE" --visibility-timeout 0
```

## Prüfen, ob es geht
```bash
aws sqs get-queue-attributes --queue-url "$QUEUE_URL" --attribute-names VisibilityTimeout
aws sqs receive-message --queue-url "$QUEUE_URL" --wait-time-seconds 10 --query 'Messages[0].Body'
aws sqs receive-message --queue-url "$QUEUE_URL" --wait-time-seconds 5
```
Erwartet: Wert `180`, dann `"test"`, dann keine Ausgabe (die Nachricht ist versteckt).

## Typische Fehler
- Nachricht wird doppelt verarbeitet → Timeout kürzer als die Verarbeitung → erhöhen.
- Lambda-Trigger lässt sich nicht anlegen → Funktions-Timeout ist länger als das Visibility Timeout → zuerst die Queue anpassen.
- Nach einem Absturz dauert der nächste Versuch sehr lange → Timeout zu hoch → senken, bei Bedarf mit Schritt 4 verlängern.

## Aufräumen
```bash
aws sqs delete-queue --queue-url "$QUEUE_URL"
```

## Mehr dazu
- [AWS: Visibility Timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)
- [AWS: Queue für Lambda einstellen](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html)
- [Lambda mit SQS-Trigger](../lambda/sqs-trigger.md)
