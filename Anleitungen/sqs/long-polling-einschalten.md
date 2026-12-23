[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Long Polling einschalten

**Dienst:** SQS · **Stichwörter:** sqs, long polling, short polling, ReceiveMessageWaitTimeSeconds, WaitTimeSeconds, receive message wait time, leere antworten, NumberOfEmptyReceives, kosten senken

## Ziel
`receive-message` wartet bis zu 20 Sekunden auf eine Nachricht, statt sofort leer zu antworten. Das spart Aufrufe.

## Voraussetzungen
Keine. Eine bestehende Queue geht auch: dann in der CLI nur Schritt 2 mit deren URL.

## Schritte in der Konsole
1. SQS → Queue wählen → **Edit**.
2. **Receive message wait time** auf `20` Sekunden setzen (Maximum).
3. **Save**.

## Schritte mit der CLI
```bash
# 1. Queue anlegen
QUEUE_URL=$(aws sqs create-queue --queue-name bestellungen-queue \
  --query QueueUrl --output text)

# 2. Long Polling für die ganze Queue einschalten
aws sqs set-queue-attributes --queue-url "$QUEUE_URL" \
  --attributes ReceiveMessageWaitTimeSeconds=20
```
Nur für einen Aufruf, ohne die Queue zu ändern:
```bash
aws sqs receive-message --queue-url "$QUEUE_URL" --wait-time-seconds 20
```

## Prüfen, ob es geht
```bash
aws sqs get-queue-attributes --queue-url "$QUEUE_URL" \
  --attribute-names ReceiveMessageWaitTimeSeconds
sleep 60   # so lange kann es dauern, bis die Einstellung wirkt
time aws sqs receive-message --queue-url "$QUEUE_URL"
```
Erwartet: Wert `20`, und der Empfang auf der leeren Queue dauert rund 20 Sekunden.

## Typische Fehler
- Antwort kommt sofort leer → der Aufruf setzt `--wait-time-seconds 0` und übersteuert die Queue → Parameter weglassen.
- Programm bricht mit Timeout ab → HTTP-Timeout des Clients ist kürzer als die Wartezeit → Client-Timeout erhöhen.

## Aufräumen
```bash
aws sqs delete-queue --queue-url "$QUEUE_URL"
```

## Mehr dazu
- [AWS: Short und Long Polling](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-short-and-long-polling.html)
- [Python-Worker auf EC2](python-worker-auf-ec2.md)
- [Nachrichten senden, empfangen, löschen](nachrichten-senden-empfangen-loeschen.md)
