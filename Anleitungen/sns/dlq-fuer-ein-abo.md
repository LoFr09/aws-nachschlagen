[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Dead-Letter Queue für ein SNS-Abo

**Dienst:** SNS, SQS · **Stichwörter:** sns, dlq, dead-letter queue, abo, redrive policy, RedrivePolicy, deadLetterTargetArn, zustellung fehlgeschlagen, NumberOfNotificationsFailed

## Ziel
Kann SNS eine Nachricht nicht zustellen, landet sie in `abo-dlq` statt verloren zu gehen.

## Voraussetzungen
`jq` ist installiert. Die DLQ hängt am **Abo**, nicht am Topic, und liegt im selben Konto und in derselben Region.

## Schritte in der Konsole
1. SQS → **Create queue** → **Standard** → Name `abo-dlq` → **Create queue**.
2. Bei der Queue **Edit** → **Access policy**: JSON aus Schritt 2 der CLI einfügen → **Save**.
3. SNS → **Subscriptions** → Abo wählen → **Edit**.
4. **Redrive policy (dead-letter queue)** aufklappen → **Enabled** → ARN von `abo-dlq`.
5. **Save changes**.

## Schritte mit der CLI
```bash
# 1. Topic, Ziel-Queue und DLQ
TOPIC_ARN=$(aws sns create-topic --name meldungen-topic --query TopicArn --output text)
ZIEL_URL=$(aws sqs create-queue --queue-name ziel-queue --query QueueUrl --output text)
ZIEL_ARN=$(aws sqs get-queue-attributes --queue-url "$ZIEL_URL" \
  --attribute-names QueueArn --query Attributes.QueueArn --output text)
DLQ_URL=$(aws sqs create-queue --queue-name abo-dlq \
  --attributes MessageRetentionPeriod=1209600 --query QueueUrl --output text)
DLQ_ARN=$(aws sqs get-queue-attributes --queue-url "$DLQ_URL" \
  --attribute-names QueueArn --query Attributes.QueueArn --output text)

# 2. DLQ lässt das Topic senden
cat > dlq-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "sns.amazonaws.com" },
      "Action": "sqs:SendMessage",
      "Resource": "$DLQ_ARN",
      "Condition": { "ArnEquals": { "aws:SourceArn": "$TOPIC_ARN" } }
    }
  ]
}
EOF
jq -n --rawfile p dlq-policy.json '{Policy: $p}' > dlq-attribute.json
aws sqs set-queue-attributes --queue-url "$DLQ_URL" --attributes file://dlq-attribute.json

# 3. Abo (die Ziel-Queue hat absichtlich keine Policy, damit die Zustellung scheitert)
ABO_ARN=$(aws sns subscribe --topic-arn "$TOPIC_ARN" --protocol sqs \
  --notification-endpoint "$ZIEL_ARN" --return-subscription-arn \
  --query SubscriptionArn --output text)

# 4. DLQ am Abo eintragen
aws sns set-subscription-attributes --subscription-arn "$ABO_ARN" \
  --attribute-name RedrivePolicy \
  --attribute-value "{\"deadLetterTargetArn\": \"$DLQ_ARN\"}"
```

## Prüfen, ob es geht
```bash
aws sns publish --topic-arn "$TOPIC_ARN" --message "nicht zustellbar"
aws sqs receive-message --queue-url "$DLQ_URL" --wait-time-seconds 20 \
  --query 'Messages[0].Body' --output text
```
Erwartet: die Nachricht `nicht zustellbar` liegt in der DLQ. Bei leerer Antwort nochmals empfangen.

## Typische Fehler
- DLQ bleibt leer → Queue Policy der DLQ fehlt oder ist noch keine 60 Sekunden alt → nochmals senden.
- DLQ bleibt lange leer → bei Serverfehlern versucht es SNS zuerst weiter, bei Lambda und SQS bis 23 Tage.
- Fehler im Lambda-Code landen nicht hier → die Zustellung hat geklappt → [DLQ an der Funktion](../lambda/destinations-und-dlq-bei-async.md) einrichten.
- FIFO-Topic → die DLQ muss auch FIFO sein.

## Aufräumen
```bash
aws sns delete-topic --topic-arn "$TOPIC_ARN"
aws sqs delete-queue --queue-url "$ZIEL_URL"
aws sqs delete-queue --queue-url "$DLQ_URL"
rm -f dlq-policy.json dlq-attribute.json
```

## Mehr dazu
- [AWS: DLQ für ein Abo einrichten](https://docs.aws.amazon.com/sns/latest/dg/sns-configure-dead-letter-queue.html)
- [AWS: Wiederholungen bei SNS](https://docs.aws.amazon.com/sns/latest/dg/sns-message-delivery-retries.html)
- [Alarm auf Queue-Länge](../sqs/alarm-auf-queue-laenge.md)
