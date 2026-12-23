[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Pro Protokoll einen anderen Text senden

**Dienst:** SNS · **Stichwörter:** sns, message-structure json, message structure, default, sms kurz, email lang, sqs json, verschiedene texte, InvalidParameter, No default entry in JSON message body

## Ziel
Eine Veröffentlichung, drei Texte: Mail ausführlich, SMS kurz, SQS als JSON.

## Voraussetzungen
`jq` ist installiert. Zugriff auf ein Postfach.

## Schritte in der Konsole
1. SNS → Topic → **Publish message**.
2. Message structure: **Custom payload for each delivery protocol**.
3. Im JSON die Texte pro Protokoll anpassen, `default` stehen lassen.
4. **Publish message**.

## Schritte mit der CLI
```bash
# 1. Topic mit Mail-Abo, danach Link in der Mail anklicken
TOPIC_ARN=$(aws sns create-topic --name status-topic --query TopicArn --output text)
aws sns subscribe --topic-arn "$TOPIC_ARN" --protocol email \
  --notification-endpoint ops@example.com

# 2. Queue abonnieren
QUEUE_URL=$(aws sqs create-queue --queue-name status-queue --query QueueUrl --output text)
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
aws sns subscribe --topic-arn "$TOPIC_ARN" --protocol sqs \
  --notification-endpoint "$QUEUE_ARN" --attributes RawMessageDelivery=true

# 3. Texte. Jeder Wert ist ein String, darum \" im SQS-Text.
cat > texte.json <<'EOF'
{
  "default": "Server web-1 ist ausgefallen.",
  "email": "Server web-1 ist ausgefallen.\nBitte im Dashboard nachsehen.",
  "sms": "web-1 down",
  "sqs": "{\"server\":\"web-1\",\"status\":\"down\"}"
}
EOF

# 4. Senden
aws sns publish --topic-arn "$TOPIC_ARN" --subject "Stoerung web-1" \
  --message-structure json --message file://texte.json
```

## Prüfen, ob es geht
```bash
aws sqs receive-message --queue-url "$QUEUE_URL" --wait-time-seconds 20 \
  --query 'Messages[0].Body' --output text
```
Erwartet: in der Queue `{"server":"web-1","status":"down"}`, in der Mail der zweizeilige Text.

## Typische Fehler
- Senden scheitert → der Schlüssel `default` fehlt, er ist Pflicht.
- Empfänger bekommt das ganze JSON → `--message-structure json` vergessen.
- Senden scheitert bei `sqs` → Wert ist ein Objekt statt ein String → mit `\"` schreiben.

## Aufräumen
```bash
aws sns delete-topic --topic-arn "$TOPIC_ARN"
aws sqs delete-queue --queue-url "$QUEUE_URL"
rm -f queue-policy.json queue-attribute.json texte.json
```

## Mehr dazu
- [AWS: Texte pro Plattform](https://docs.aws.amazon.com/sns/latest/dg/sns-send-custom-platform-specific-payloads-mobile-devices.html)
- [Topic mit E-Mail-Abo](topic-mit-email-abo.md)
- [Raw Message Delivery](raw-message-delivery.md)
