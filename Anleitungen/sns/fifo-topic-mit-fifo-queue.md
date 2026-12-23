[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# FIFO-Topic mit FIFO-Queue

**Dienst:** SNS, SQS · **Stichwörter:** sns, sqs, fifo topic, .fifo, reihenfolge, message group id, deduplication, FifoTopic, ContentBasedDeduplication, InvalidParameter

## Ziel
Nachrichten an `preise.fifo` kommen in `preise-queue.fifo` in der richtigen Reihenfolge und ohne Duplikate an.

## Voraussetzungen
`jq` ist installiert. An ein FIFO-Topic lassen sich nur SQS-Queues hängen, keine Mail, SMS, HTTPS oder Lambda.

## Schritte in der Konsole
1. SNS → **Create topic** → **FIFO** → Name `preise.fifo`.
2. **Content-based message deduplication** einschalten → **Create topic**.
3. SQS → **Create queue** → **FIFO** → Name `preise-queue.fifo`.
4. **Content-based deduplication** einschalten → **Create queue**.
5. In der Queue **Subscribe to Amazon SNS topic** → `preise.fifo` → **Save**.

## Schritte mit der CLI
```bash
# 1. Topic und Queue, beide Namen enden auf .fifo
TOPIC_ARN=$(aws sns create-topic --name preise.fifo \
  --attributes FifoTopic=true,ContentBasedDeduplication=true \
  --query TopicArn --output text)
QUEUE_URL=$(aws sqs create-queue --queue-name preise-queue.fifo \
  --attributes FifoQueue=true,ContentBasedDeduplication=true \
  --query QueueUrl --output text)
QUEUE_ARN=$(aws sqs get-queue-attributes --queue-url "$QUEUE_URL" \
  --attribute-names QueueArn --query Attributes.QueueArn --output text)

# 2. Queue lässt das Topic senden
cat > queue-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "sns.amazonaws.com" },
      "Action": "sqs:SendMessage",
      "Resource": "$QUEUE_ARN",
      "Condition": { "ArnEquals": { "aws:SourceArn": "$TOPIC_ARN" } }
    }
  ]
}
EOF
jq -n --rawfile p queue-policy.json '{Policy: $p}' > queue-attribute.json
aws sqs set-queue-attributes --queue-url "$QUEUE_URL" --attributes file://queue-attribute.json

# 3. Abo, Raw = nur der reine Text kommt an
aws sns subscribe --topic-arn "$TOPIC_ARN" --protocol sqs \
  --notification-endpoint "$QUEUE_ARN" --attributes RawMessageDelivery=true
```

## Prüfen, ob es geht
```bash
for i in 1 2 3; do
  aws sns publish --topic-arn "$TOPIC_ARN" --message-group-id artikel-7 --message "preis-$i"
done
aws sns publish --topic-arn "$TOPIC_ARN" --message-group-id artikel-7 --message "preis-1"
sleep 5
aws sqs receive-message --queue-url "$QUEUE_URL" --wait-time-seconds 10 \
  --max-number-of-messages 10 --query 'Messages[].Body'
```
Erwartet: `preis-1`, `preis-2`, `preis-3` in dieser Reihenfolge, `preis-1` nur einmal.

## Typische Fehler
- Anlegen scheitert → Name endet nicht auf `.fifo`.
- `publish` scheitert → `--message-group-id` fehlt.
- Mail-, HTTPS- oder Lambda-Abo wird abgelehnt → geht nur über eine Queue → Lambda an die Queue hängen.
- Queue bleibt leer → Queue Policy fehlt oder ist noch keine 60 Sekunden alt → nochmals mit neuem Text senden.

## Aufräumen
```bash
aws sns delete-topic --topic-arn "$TOPIC_ARN"
aws sqs delete-queue --queue-url "$QUEUE_URL"
rm -f queue-policy.json queue-attribute.json
```

## Mehr dazu
- [AWS: Zustellung bei FIFO-Topics](https://docs.aws.amazon.com/sns/latest/dg/fifo-message-delivery.html)
- [AWS: Deduplizierung](https://docs.aws.amazon.com/sns/latest/dg/fifo-message-dedup.html)
- [FIFO-Queue anlegen](../sqs/fifo-queue-anlegen.md)
