[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lesbare Nachricht statt JSON mit dem Input Transformer

**Dienst:** EventBridge, SNS · **Stichwörter:** eventbridge, input transformer, inputpathsmap, inputtemplate, lesbare mail, nachricht umformen, text statt json, put-targets, sns

## Ziel
Aus dem JSON einer Bestellung wird eine Mail mit zwei Sätzen.

## Voraussetzungen
Ein Postfach, in dem du die Bestätigungsmail anklicken kannst.

## Schritte in der Konsole
Topic `bestell-mail` mit Mail-Abo anlegen (**SNS → Create topic → Standard**, dann **Create subscription → Email**, Mail bestätigen). Dann:
1. **EventBridge → Event buses → default → Rules → Create rule → Advanced Builder**.
2. Name `bestellung-als-mail`, **Rule with an event pattern** → **Next**.
3. **Custom pattern (JSON editor)**, Inhalt von `pattern.json` (unten) einfügen → **Next**.
4. **AWS service → SNS topic** → `bestell-mail`.
5. **Additional settings → Configure target input → Input transformer → Configure input transformer**.
6. Input path:
   ```json
   {"nr": "$.detail.id", "betrag": "$.detail.betrag", "zeit": "$.time"}
   ```
7. Template:
   ```text
   "Neue Bestellung <nr> über <betrag> Franken."
   "Eingegangen um <zeit> (UTC)."
   ```
8. **Confirm** → **Next** bis **Create rule**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
MAIL=kontakt@example.com   # deine Adresse

# 1. Topic, Abo, Topic Policy
TOPIC_ARN=$(aws sns create-topic --name bestell-mail --query TopicArn --output text)
aws sns subscribe --topic-arn $TOPIC_ARN --protocol email --notification-endpoint $MAIL   # Mail bestätigen
cat > topic-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "events.amazonaws.com" },
      "Action": "sns:Publish",
      "Resource": "$TOPIC_ARN"
    }
  ]
}
EOF
aws sns set-topic-attributes --topic-arn $TOPIC_ARN \
  --attribute-name Policy --attribute-value file://topic-policy.json

# 2. Regel
cat > pattern.json <<'EOF'
{
  "source": ["firma.webshop"],
  "detail-type": ["Bestellung erstellt"]
}
EOF
aws events put-rule --name bestellung-als-mail --event-pattern file://pattern.json

# 3. Ziel mit Input Transformer
cat > ziel.json <<EOF
[
  {
    "Id": "1",
    "Arn": "$TOPIC_ARN",
    "InputTransformer": {
      "InputPathsMap": {
        "nr": "\$.detail.id",
        "betrag": "\$.detail.betrag",
        "zeit": "\$.time"
      },
      "InputTemplate": "\"Neue Bestellung <nr> über <betrag> Franken.\"\n\"Eingegangen um <zeit> (UTC).\""
    }
  }
]
EOF
aws events put-targets --rule bestellung-als-mail --targets file://ziel.json
```

Template für JSON statt Text, z. B. für Lambda oder SQS:
```text
{"nummer": <nr>, "betrag": <betrag>, "regel": <aws.events.rule-name>}
```

## Prüfen, ob es geht
```bash
cat > ereignis.json <<'EOF'
[
  {
    "Source": "firma.webshop",
    "DetailType": "Bestellung erstellt",
    "Detail": "{\"id\": \"A-100\", \"betrag\": 250}"
  }
]
EOF
aws events put-events --entries file://ereignis.json
```
Erwartet: `FailedEntryCount` 0 und eine Mail «Neue Bestellung A-100 über 250 Franken.»

## Typische Fehler
- Template abgelehnt → jede Textzeile braucht eigene Anführungszeichen, in der Datei als `\"` geschrieben.
- Wert fehlt in der Mail → Pfad falsch. EventBridge meldet das nicht. Pfad am Beispiel-Event prüfen.
- JSON kaputt beim Empfänger → um `<objekt>` oder `<liste>` keine Anführungszeichen setzen.
- Zeit stimmt nicht → `$.time` ist immer UTC.

## Aufräumen
```bash
aws events remove-targets --rule bestellung-als-mail --ids 1
aws events delete-rule --name bestellung-als-mail
aws sns delete-topic --topic-arn $TOPIC_ARN
```

## Mehr dazu
- [AWS: Input Transformer](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-transform-target-input.html)
- [Mail, wenn eine Instanz stoppt](aufgaben/mail-wenn-instanz-stoppt.md)
- [Topic Policy für EventBridge](../../Policy/sqs-sns/sns-topic-policy-eventbridge.md)
