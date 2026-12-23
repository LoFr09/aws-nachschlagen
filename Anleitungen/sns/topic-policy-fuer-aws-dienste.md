[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Topic Policy: CloudWatch, EventBridge und S3 dürfen veröffentlichen

**Dienst:** SNS · **Stichwörter:** sns, topic policy, access policy, sns:Publish, cloudwatch.amazonaws.com, events.amazonaws.com, s3.amazonaws.com, aws:SourceAccount, set-topic-attributes, AuthorizationError

## Ziel
CloudWatch-Alarme, EventBridge-Regeln und ein S3-Bucket dürfen an `betrieb-topic` senden.

## Voraussetzungen
Keine. Lass Statements weg, deren Dienst du nicht brauchst.

## Schritte in der Konsole
1. SNS → **Topics** → `betrieb-topic` → **Edit**.
2. **Access policy** aufklappen.
3. JSON aus Schritt 2 der CLI einfügen, mit deiner ARN und Kontonummer.
4. **Save changes**.

## Schritte mit der CLI
```bash
KONTO=$(aws sts get-caller-identity --query Account --output text)
BUCKET=eingang-$KONTO   # Name deines Buckets

# 1. Topic
TOPIC_ARN=$(aws sns create-topic --name betrieb-topic --query TopicArn --output text)

# 2. Policy: ein Statement pro Dienst
cat > topic-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "CloudWatchAlarme",
      "Effect": "Allow",
      "Principal": { "Service": "cloudwatch.amazonaws.com" },
      "Action": "sns:Publish",
      "Resource": "$TOPIC_ARN",
      "Condition": { "StringEquals": { "aws:SourceAccount": "$KONTO" } }
    },
    {
      "Sid": "EventBridgeRegeln",
      "Effect": "Allow",
      "Principal": { "Service": "events.amazonaws.com" },
      "Action": "sns:Publish",
      "Resource": "$TOPIC_ARN"
    },
    {
      "Sid": "S3Bucket",
      "Effect": "Allow",
      "Principal": { "Service": "s3.amazonaws.com" },
      "Action": "sns:Publish",
      "Resource": "$TOPIC_ARN",
      "Condition": {
        "ArnLike": { "aws:SourceArn": "arn:aws:s3:::$BUCKET" },
        "StringEquals": { "aws:SourceAccount": "$KONTO" }
      }
    }
  ]
}
EOF

# 3. Policy setzen (ersetzt die alte ganz)
aws sns set-topic-attributes --topic-arn "$TOPIC_ARN" \
  --attribute-name Policy --attribute-value file://topic-policy.json
```

## Prüfen, ob es geht
Alarm anlegen, von Hand auslösen und das Ergebnis lesen:
```bash
aws cloudwatch put-metric-alarm --alarm-name policy-test \
  --namespace Test --metric-name Test --statistic Sum --period 60 \
  --evaluation-periods 1 --threshold 1 \
  --comparison-operator GreaterThanThreshold --alarm-actions "$TOPIC_ARN"
aws cloudwatch set-alarm-state --alarm-name policy-test \
  --state-value ALARM --state-reason Test
sleep 10
aws cloudwatch describe-alarm-history --alarm-name policy-test \
  --history-item-type Action --query 'AlarmHistoryItems[].HistorySummary'
```
Erwartet: `Successfully executed action` mit der Topic-ARN.

## Typische Fehler
- Regel läuft, Topic bekommt nichts → Statement für `events.amazonaws.com` fehlt.
- S3 lehnt das Ziel ab → Bucket-Name oder Konto in der `Condition` falsch, oder Bucket in anderer Region.
- Früherer Dienst sendet nicht mehr → Policy wurde ersetzt → alle Statements zusammen setzen.
- Policy stimmt, trotzdem nichts → Topic ist verschlüsselt → [Key Policy ergänzen](verschluesselung-mit-kms.md).

## Aufräumen
```bash
aws cloudwatch delete-alarms --alarm-names policy-test
aws sns delete-topic --topic-arn "$TOPIC_ARN"
rm -f topic-policy.json
```

## Mehr dazu
- [AWS: Zugriffsbeispiele für SNS](https://docs.aws.amazon.com/sns/latest/dg/sns-access-policy-use-cases.html)
- [AWS: Rechte für EventBridge-Ziele](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-use-resource-based.html)
- [Policy: SNS für EventBridge](../../Policy/sqs-sns/sns-topic-policy-eventbridge.md)
- [Policy: SNS für S3](../../Policy/sqs-sns/sns-topic-policy-s3.md)
