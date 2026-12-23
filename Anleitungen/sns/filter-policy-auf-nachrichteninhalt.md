[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Filter Policy: Abo bekommt nur passende Nachrichten

**Dienst:** SNS, SQS · **Stichwörter:** sns, filter policy, FilterPolicy, FilterPolicyScope, MessageBody, MessageAttributes, nachricht filtern, numeric, NumberOfNotificationsFilteredOut

## Ziel
`grosse-bestellungen` bekommt nur Nachrichten mit `typ` = `bestellung` und `betrag` ab 100. Gefiltert wird nach dem JSON-Inhalt.

## Voraussetzungen
`jq` ist installiert. Der Sender schickt gültiges JSON als Nachricht.

## Schritte in der Konsole
1. SNS → **Subscriptions** → Abo wählen → **Edit**.
2. **Subscription filter policy** aufklappen und einschalten.
3. Scope **Message body** wählen.
4. JSON aus Schritt 3 der CLI einfügen → **Save changes**.

## Schritte mit der CLI
```bash
# 1. Topic und Queue, Queue lässt das Topic senden
TOPIC_ARN=$(aws sns create-topic --name filter-topic --query TopicArn --output text)
QUEUE_URL=$(aws sqs create-queue --queue-name grosse-bestellungen --query QueueUrl --output text)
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

# 3. Filter: zuerst Scope, dann Policy
cat > filter.json <<'EOF'
{
  "typ": ["bestellung"],
  "betrag": [{ "numeric": [">=", 100] }]
}
EOF
aws sns set-subscription-attributes --subscription-arn "$ABO_ARN" \
  --attribute-name FilterPolicyScope --attribute-value MessageBody
aws sns set-subscription-attributes --subscription-arn "$ABO_ARN" \
  --attribute-name FilterPolicy --attribute-value file://filter.json
```
Mehrere Felder = alle müssen passen. Mehrere Werte in einer Liste = einer reicht. Ohne Scope `MessageBody` filtert SNS nach Message Attributes.

## Prüfen, ob es geht
Ein neuer Filter braucht bis zu 15 Minuten, bis er überall wirkt.
```bash
aws sns publish --topic-arn "$TOPIC_ARN" --message '{"typ":"bestellung","betrag":250}'
aws sns publish --topic-arn "$TOPIC_ARN" --message '{"typ":"bestellung","betrag":20}'
aws sqs receive-message --queue-url "$QUEUE_URL" --wait-time-seconds 20 \
  --max-number-of-messages 10 --query 'Messages[].Body'
```
Erwartet: nur die Nachricht mit Betrag 250.

## Typische Fehler
- Es kommt gar nichts → Scope steht noch auf `MessageAttributes` → Schritt 3 wiederholen.
- Es kommt noch alles → Filter ist noch nicht aktiv → bis 15 Minuten warten.
- Zahl passt nicht → sie steht im JSON in Anführungszeichen → ohne senden.

## Aufräumen
```bash
aws sns delete-topic --topic-arn "$TOPIC_ARN"
aws sqs delete-queue --queue-url "$QUEUE_URL"
rm -f queue-policy.json queue-attribute.json filter.json
```

## Mehr dazu
- [AWS: Filter Policys](https://docs.aws.amazon.com/sns/latest/dg/sns-subscription-filter-policies.html)
- [AWS: Zahlen vergleichen](https://docs.aws.amazon.com/sns/latest/dg/numeric-value-matching.html)
- [Fan-out an zwei Queues](fanout-an-zwei-queues.md)
