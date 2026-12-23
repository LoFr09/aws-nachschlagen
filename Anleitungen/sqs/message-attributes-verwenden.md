[Startseite](../../README.md) · [SQS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Message Attributes mitsenden und lesen

**Dienst:** SQS · **Stichwörter:** sqs, message attributes, metadaten, DataType, StringValue, message-attribute-names, messageAttributes, stringValue, attribut fehlt

## Ziel
Eine Nachricht trägt Zusatzangaben (`typ`, `menge`), ohne dass der Empfänger den Body öffnen muss.

## Voraussetzungen
Keine. Attribute sind nicht verschlüsselt, also keine Geheimnisse hineinschreiben.

## Schritte in der Konsole
1. SQS → Queue → **Send and receive messages**.
2. Message body eingeben.
3. **Message attributes** aufklappen: Name `typ`, Type **String**, Value `bestellung`.
4. **Add new attribute**: Name `menge`, Type **Number**, Value `3`.
5. **Send message**.

## Schritte mit der CLI
```bash
# 1. Queue anlegen
QUEUE_URL=$(aws sqs create-queue --queue-name attribut-queue --query QueueUrl --output text)

# 2. Attribute als Datei. Zahlen stehen auch in StringValue.
cat > attribute.json <<'EOF'
{
  "typ":   { "DataType": "String", "StringValue": "bestellung" },
  "menge": { "DataType": "Number", "StringValue": "3" }
}
EOF

# 3. Senden
aws sqs send-message --queue-url "$QUEUE_URL" --message-body "A-100" \
  --message-attributes file://attribute.json
```
In einer Lambda mit SQS-Trigger liest du sie so:
```python
def lambda_handler(event, context):
    for record in event["Records"]:
        attribute = record["messageAttributes"]
        print(record["body"], attribute["typ"]["stringValue"], attribute["menge"]["stringValue"])
```

## Prüfen, ob es geht
```bash
aws sqs receive-message --queue-url "$QUEUE_URL" --wait-time-seconds 10 \
  --message-attribute-names All \
  --query 'Messages[0].{Body: Body, Attribute: MessageAttributes}'
```
Erwartet: Body `A-100` und beide Attribute mit ihren Werten.

## Typische Fehler
- Attribute fehlen beim Empfang → `--message-attribute-names All` vergessen.
- Senden abgelehnt → Attributwert ist leer oder `DataType` fehlt.
- Attribute aus SNS fehlen in der Queue → ohne Raw Message Delivery stehen sie im Body unter `MessageAttributes` → [Raw Message Delivery](../sns/raw-message-delivery.md).

## Aufräumen
```bash
aws sqs delete-queue --queue-url "$QUEUE_URL"
rm -f attribute.json
```

## Mehr dazu
- [AWS: Message Metadata](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-message-metadata.html)
- [Lambda mit SQS-Trigger](../lambda/sqs-trigger.md)
