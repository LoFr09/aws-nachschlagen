[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Raw Message Delivery: nur der reine Text kommt an

**Dienst:** SNS, SQS · **Stichwörter:** sns, raw message delivery, RawMessageDelivery, json hülle, envelope, Message feld, sqs body, KeyError, message attributes

## Ziel
In der Queue steht genau die gesendete Nachricht, ohne das SNS-JSON drumherum.

## Voraussetzungen
`jq` ist installiert. Abo vom Typ SQS, HTTP/S oder Firehose. Bei Lambda und Mail gibt es die Einstellung nicht.

## Schritte in der Konsole
1. SNS → **Topics** → Topic öffnen.
2. Unter **Subscriptions** das Abo wählen → **Edit**.
3. **Enable raw message delivery** anhaken.
4. **Save changes**.

## Schritte mit der CLI
```bash
# 1. Topic und Queue, Queue lässt das Topic senden
TOPIC_ARN=$(aws sns create-topic --name raw-topic --query TopicArn --output text)
QUEUE_URL=$(aws sqs create-queue --queue-name raw-queue --query QueueUrl --output text)
QUEUE_ARN=$(aws sqs get-queue-attributes --queue-url "$QUEUE_URL" \
  --attribute-names QueueArn --query Attributes.QueueArn --output text)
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

# 2. Abo
ABO_ARN=$(aws sns subscribe --topic-arn "$TOPIC_ARN" --protocol sqs \
  --notification-endpoint "$QUEUE_ARN" --return-subscription-arn \
  --query SubscriptionArn --output text)

# 3. Raw einschalten
aws sns set-subscription-attributes --subscription-arn "$ABO_ARN" \
  --attribute-name RawMessageDelivery --attribute-value true
```

## Prüfen, ob es geht
```bash
aws sns publish --topic-arn "$TOPIC_ARN" --message '{"bestellung":"A-100"}'
aws sqs receive-message --queue-url "$QUEUE_URL" --wait-time-seconds 20 \
  --query 'Messages[0].Body' --output text
```
Erwartet: genau `{"bestellung":"A-100"}`. Ohne Raw stünde dort ein JSON mit `"Type" : "Notification"`.

## Typische Fehler
- Empfänger bricht nach dem Umstellen ab → er liest noch das Feld `Message` → Code anpassen, der Body ist jetzt die Nachricht.
- Attribute fehlen bei HTTP/S oder Firehose → mit Raw werden sie dort nicht mitgeschickt.
- Einstellung wirkt nicht → sie gilt pro Abo → richtiges Abo prüfen.
- Queue bleibt leer → Queue Policy fehlt oder ist noch keine 60 Sekunden alt → nochmals senden.

## Aufräumen
```bash
aws sns delete-topic --topic-arn "$TOPIC_ARN"
aws sqs delete-queue --queue-url "$QUEUE_URL"
rm -f queue-policy.json queue-attribute.json
```

## Mehr dazu
- [AWS: Raw Message Delivery](https://docs.aws.amazon.com/sns/latest/dg/sns-large-payload-raw-message-delivery.html)
- [Fan-out an zwei Queues](fanout-an-zwei-queues.md)
- [Message Attributes](../sqs/message-attributes-verwenden.md)
