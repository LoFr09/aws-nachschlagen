[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlgeschlagene asynchrone Aufrufe auffangen (Destination oder DLQ)

**Dienst:** Lambda, SQS · **Stichwörter:** lambda, destination, on failure, on success, dead-letter queue, dlq, asynchron, invocation-type event, retry, put-function-event-invoke-config, sqs:SendMessage, RetriesExhausted, DestinationDeliveryFailures

## Ziel
Scheitert ein asynchroner Aufruf von `report-schreiber` endgültig, landet er in der Queue `lambda-fehler`.

| | Destination | DLQ |
|---|---|---|
| Inhalt | Event, Fehlermeldung, Antwort | nur das Event |
| Bei Erfolg möglich | ja | nein |
| Ziele | SQS, SNS, Lambda, EventBridge, S3 (nur Fehler) | SQS, SNS |

Nimm die Destination, ausser die Aufgabe verlangt eine DLQ.

## Voraussetzungen
- Funktion existiert: [Funktion mit eigener Rolle erstellen](funktion-mit-eigener-rolle-erstellen.md).
- Gilt nur für asynchrone Aufrufe (S3, SNS, EventBridge, `--invocation-type Event`). Bei SQS-Triggern gehört die DLQ an die Queue: [Queue mit DLQ](../sqs/queue-mit-dead-letter-queue.md).

## Schritte in der Konsole
1. SQS → **Create queue** → **Standard**, Name `lambda-fehler` → **Create queue**.
2. Rolle der Funktion in IAM öffnen → **Add permissions** → **Create inline policy** → **JSON** → Policy aus CLI-Schritt 2 einfügen, bei `Resource` die ARN der Queue → **Next** → Name `fehler-queue` → **Create policy**.
3. Lambda → `report-schreiber` → **Add destination**.
4. Source **Asynchronous invocation**, Condition **On failure**.
5. Destination type **SQS queue**, Queue `lambda-fehler` → **Save**.

Nur wenn eine DLQ verlangt ist, statt 3 bis 5: **Configuration** → **Asynchronous invocation** → **Edit** → **Dead-letter queue service** **Amazon SQS** → Queue wählen → **Save**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
FUNKTION=report-schreiber
ROLLE=report-schreiber-rolle

# 1. Queue (Standard, FIFO geht nicht)
QUEUE_URL=$(aws sqs create-queue --queue-name lambda-fehler --query QueueUrl --output text)
QUEUE_ARN=$(aws sqs get-queue-attributes --queue-url $QUEUE_URL \
  --attribute-names QueueArn --query Attributes.QueueArn --output text)

# 2. Rolle der Funktion darf in die Queue schreiben
cat > queue-senden.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sqs:SendMessage",
      "Resource": "$QUEUE_ARN"
    }
  ]
}
EOF
aws iam put-role-policy --role-name $ROLLE --policy-name fehler-queue \
  --policy-document file://queue-senden.json
sleep 10

# 3. Destination setzen. 0 Wiederholungen, damit der Test schnell geht.
aws lambda put-function-event-invoke-config --function-name $FUNKTION \
  --maximum-retry-attempts 0 \
  --destination-config "{\"OnFailure\":{\"Destination\":\"$QUEUE_ARN\"}}"
```
Nur wenn eine DLQ verlangt ist, statt Schritt 3:
```bash
aws lambda update-function-configuration --function-name $FUNKTION \
  --dead-letter-config TargetArn=$QUEUE_ARN
```

## Prüfen, ob es geht
```bash
# Testcode, der immer scheitert
cat > lambda_function.py <<'EOF'
def lambda_handler(event, context):
    raise ValueError("Testfehler")
EOF
rm -f funktion.zip && zip funktion.zip lambda_function.py
aws lambda update-function-code --function-name $FUNKTION --zip-file fileb://funktion.zip
aws lambda wait function-updated-v2 --function-name $FUNKTION

aws lambda invoke --function-name $FUNKTION --invocation-type Event \
  --cli-binary-format raw-in-base64-out --payload '{"bestellung": "A-100"}' antwort.json
aws sqs receive-message --queue-url $QUEUE_URL --wait-time-seconds 20
```
Erwartet: `invoke` meldet `StatusCode` 202. Die Nachricht enthält `"condition":"RetriesExhausted"`, `requestPayload` und `Testfehler`. Bei der DLQ steht nur `{"bestellung": "A-100"}` im Body, und sie kommt erst nach zwei Wiederholungen (etwa 3 Minuten).

Nach dem Test den richtigen Code wieder hochladen und Wiederholungen auf den Standard stellen:
```bash
aws lambda update-function-event-invoke-config --function-name $FUNKTION --maximum-retry-attempts 2
```

## Typische Fehler
- Queue bleibt leer → asynchron aufrufen, mit `--invocation-type Event`.
- Queue bleibt leer, Metrik `DestinationDeliveryFailures` steigt → der Rolle `sqs:SendMessage` geben (Schritt 2).
- Nachricht kommt erst nach Minuten → Wiederholungen laufen noch, zum Testen `0` setzen.
- FIFO-Queue geht nicht → Standard-Queue nehmen.
- Queue mit eigenem KMS-Key → Rolle und Key Policy brauchen `kms:GenerateDataKey` und `kms:Decrypt`.

## Aufräumen
```bash
aws lambda delete-function-event-invoke-config --function-name $FUNKTION
aws lambda update-function-configuration --function-name $FUNKTION --dead-letter-config TargetArn=
aws iam delete-role-policy --role-name $ROLLE --policy-name fehler-queue
aws sqs delete-queue --queue-url $QUEUE_URL
```

## Mehr dazu
- [AWS: Destinations und DLQ](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-retain-records.html)
- [AWS: Wiederholungen einstellen](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-configuring.html)
- [DLQ für ein SNS-Abo](../sns/dlq-fuer-ein-abo.md)
