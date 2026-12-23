[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Queue Policy: SNS und S3 dürfen senden

**Dienst:** SQS, SNS, S3 · **Stichwörter:** sqs, queue policy, access policy, sqs:SendMessage, aws:SourceArn, aws:SourceAccount, s3 event notification, sns subscription, Unable to validate the following destination configurations

## Ziel
In `eingang-queue` schreiben genau ein SNS-Topic und genau ein S3-Bucket.

## Voraussetzungen
`jq` ist installiert. Topic, Bucket und Queue liegen in derselben Region. Für den Weg in der Konsole gibt es sie schon.

## Schritte in der Konsole
1. SQS → `eingang-queue` → **Edit**.
2. Bei **Access policy** das JSON aus Schritt 2 der CLI einfügen, mit deinen ARNs.
3. **Save**.
4. SNS → Topic → **Create subscription** → Protocol **Amazon SQS** → Queue-ARN → **Create subscription**.
5. S3 → Bucket → **Properties** → **Event notifications** → **Create event notification**.
6. Name, **All object create events**, Destination **SQS queue** → `eingang-queue` → **Save changes**.

## Schritte mit der CLI
```bash
KONTO=$(aws sts get-caller-identity --query Account --output text)
BUCKET=eingang-$KONTO

# 1. Queue, Topic und Bucket anlegen
QUEUE_URL=$(aws sqs create-queue --queue-name eingang-queue --query QueueUrl --output text)
QUEUE_ARN=arn:aws:sqs:eu-central-1:$KONTO:eingang-queue
TOPIC_ARN=$(aws sns create-topic --name eingang-topic --query TopicArn --output text)
aws s3api create-bucket --bucket "$BUCKET" --region eu-central-1 \
  --create-bucket-configuration LocationConstraint=eu-central-1

# 2. Queue Policy schreiben
cat > queue-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "SnsDarfSenden",
      "Effect": "Allow",
      "Principal": { "Service": "sns.amazonaws.com" },
      "Action": "sqs:SendMessage",
      "Resource": "$QUEUE_ARN",
      "Condition": { "ArnEquals": { "aws:SourceArn": "$TOPIC_ARN" } }
    },
    {
      "Sid": "S3DarfSenden",
      "Effect": "Allow",
      "Principal": { "Service": "s3.amazonaws.com" },
      "Action": "sqs:SendMessage",
      "Resource": "$QUEUE_ARN",
      "Condition": {
        "ArnLike": { "aws:SourceArn": "arn:aws:s3:::$BUCKET" },
        "StringEquals": { "aws:SourceAccount": "$KONTO" }
      }
    }
  ]
}
EOF

# 3. Policy als String in das Attribut "Policy" setzen (ersetzt die alte Policy)
jq -n --rawfile p queue-policy.json '{Policy: $p}' > queue-attribute.json
aws sqs set-queue-attributes --queue-url "$QUEUE_URL" --attributes file://queue-attribute.json

# 4. Queue am Topic abonnieren
aws sns subscribe --topic-arn "$TOPIC_ARN" --protocol sqs --notification-endpoint "$QUEUE_ARN"

# 5. S3-Meldung für neue Objekte einrichten
cat > s3-meldung.json <<EOF
{
  "QueueConfigurations": [
    { "QueueArn": "$QUEUE_ARN", "Events": ["s3:ObjectCreated:*"] }
  ]
}
EOF
aws s3api put-bucket-notification-configuration --bucket "$BUCKET" \
  --notification-configuration file://s3-meldung.json
```

## Prüfen, ob es geht
```bash
aws sns publish --topic-arn "$TOPIC_ARN" --message "von-sns"
echo test > test.txt
aws s3 cp test.txt "s3://$BUCKET/test.txt"
sleep 10
aws sqs get-queue-attributes --queue-url "$QUEUE_URL" --attribute-names ApproximateNumberOfMessages
```
Erwartet: mindestens `2` Nachrichten. S3 schickt beim Einrichten zusätzlich ein `s3:TestEvent`.

## Typische Fehler
- `Unable to validate the following destination configurations` → S3 darf nicht senden → ARN in der Policy prüfen. Nach Schritt 3 bis zu 60 Sekunden warten, dann Schritt 5 wiederholen.
- SNS meldet Erfolg, Queue bleibt leer → `aws:SourceArn` zeigt auf ein anderes Topic.
- Eine frühere Regel fehlt → `Policy` wird ganz ersetzt → alle Statements in eine Datei.
- Queue mit eigenem KMS-Key bleibt leer → Key Policy ergänzen, siehe [Verschlüsselung](verschluesselung-sse-sqs-und-kms.md).

## Aufräumen
```bash
aws s3 rm "s3://$BUCKET" --recursive
aws s3api delete-bucket --bucket "$BUCKET"
aws sns delete-topic --topic-arn "$TOPIC_ARN"
aws sqs delete-queue --queue-url "$QUEUE_URL"
rm -f queue-policy.json queue-attribute.json s3-meldung.json test.txt
```

## Mehr dazu
- [AWS: Rechte für S3-Meldungen](https://docs.aws.amazon.com/AmazonS3/latest/userguide/grant-destinations-permissions-to-s3.html)
- [AWS: Zugriffsbeispiele für SNS](https://docs.aws.amazon.com/sns/latest/dg/sns-access-policy-use-cases.html)
- [Fan-out an zwei Queues](../sns/fanout-an-zwei-queues.md)
- [S3 Event Notification](../s3/event-notification-lambda-sqs.md)
