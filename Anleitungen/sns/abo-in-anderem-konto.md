[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Queue in anderem Konto an ein Topic hängen

**Dienst:** SNS, SQS · **Stichwörter:** sns, sqs, cross-account, anderes konto, sns:Subscribe, topic policy, PendingConfirmation, AuthorizationError, abo fremdes konto

## Ziel
Das Topic `news-topic` in Konto `111122223333` (A) liefert in `news-queue` in Konto `444455556666` (B).

## Voraussetzungen
`jq` ist installiert. CLI-Profil `konto-a` und `konto-b`, je mit Adminrechten. Das Abo legt Konto B an, dann ist es sofort bestätigt.

## Schritte in der Konsole
1. Konto A: SNS → Topic → **Edit** → **Access policy** → JSON aus Schritt 1 → **Save changes**.
2. Konto B: SQS → `news-queue` → **Edit** → **Access policy** → JSON aus Schritt 2 → **Save**.
3. Konto B: in der Queue **Subscribe to Amazon SNS topic**.
4. **Enter Amazon SNS topic ARN** → ARN aus Konto A → **Save**.

## Schritte mit der CLI
```bash
KONTO_B=444455556666
export AWS_REGION=eu-central-1

# 1. Konto A: Topic, Konto B darf abonnieren
TOPIC_ARN=$(aws sns create-topic --profile konto-a --name news-topic \
  --query TopicArn --output text)
cat > topic-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "KontoBDarfAbonnieren",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::$KONTO_B:root" },
      "Action": "sns:Subscribe",
      "Resource": "$TOPIC_ARN"
    }
  ]
}
EOF
aws sns set-topic-attributes --profile konto-a --topic-arn "$TOPIC_ARN" \
  --attribute-name Policy --attribute-value file://topic-policy.json

# 2. Konto B: Queue, das Topic aus A darf senden
QUEUE_URL=$(aws sqs create-queue --profile konto-b --queue-name news-queue \
  --query QueueUrl --output text)
QUEUE_ARN=arn:aws:sqs:eu-central-1:$KONTO_B:news-queue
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
aws sqs set-queue-attributes --profile konto-b --queue-url "$QUEUE_URL" \
  --attributes file://queue-attribute.json

# 3. Konto B: abonnieren
ABO_ARN=$(aws sns subscribe --profile konto-b --topic-arn "$TOPIC_ARN" \
  --protocol sqs --notification-endpoint "$QUEUE_ARN" \
  --query SubscriptionArn --output text)
echo "$ABO_ARN"
```
Die Topic Policy ersetzt die alte. Sendet schon ein AWS-Dienst an das Topic, dessen Statement mit aufnehmen.

## Prüfen, ob es geht
```bash
aws sns publish --profile konto-a --topic-arn "$TOPIC_ARN" --message "hallo konto b"
aws sqs receive-message --profile konto-b --queue-url "$QUEUE_URL" \
  --wait-time-seconds 20 --query 'Messages[0].Body' --output text
```
Erwartet: in Schritt 3 eine echte ARN, in der Queue ein JSON mit `hallo konto b`.

## Typische Fehler
- `AuthorizationError` beim Abonnieren → Topic Policy in A fehlt, oder dem Benutzer in B fehlt `sns:Subscribe`.
- Abo bleibt `PendingConfirmation` → Konto A hat abonniert → `SubscribeURL` aus der Queue lesen und bestätigen, oder das Abo aus B anlegen.
- Abo bestätigt, Queue leer → Queue Policy in B zeigt auf ein anderes Topic oder ist noch keine 60 Sekunden alt → nochmals senden.
- Queue mit eigenem KMS-Key → dessen Key Policy muss `sns.amazonaws.com` erlauben.

## Aufräumen
```bash
aws sns unsubscribe --profile konto-b --subscription-arn "$ABO_ARN"
aws sqs delete-queue --profile konto-b --queue-url "$QUEUE_URL"
aws sns delete-topic --profile konto-a --topic-arn "$TOPIC_ARN"
rm -f topic-policy.json queue-policy.json queue-attribute.json
```

## Mehr dazu
- [AWS: SNS an SQS in anderem Konto](https://docs.aws.amazon.com/sns/latest/dg/sns-send-message-to-sqs-cross-account.html)
- [Queue aus anderem Konto benutzen](../sqs/zugriff-aus-anderem-konto.md)
- [Fan-out an zwei Queues](fanout-an-zwei-queues.md)
