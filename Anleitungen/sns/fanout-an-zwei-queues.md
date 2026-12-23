[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# SNS Fan-out: ein Topic an zwei SQS-Queues

**Dienst:** SNS, SQS · **Stichwörter:** sns, sqs, fan-out, fanout, topic an queue, subscription sqs, queue policy, sqs:SendMessage, aws:SourceArn, raw message delivery, zwei queues, publish

## Ziel
Eine Nachricht an das Topic `bestellungen-topic` landet in **beiden** Queues `lager-queue` und `rechnung-queue`.

## Voraussetzungen
Nichts. Topic und Queues werden hier angelegt. Wichtig: Jede Queue braucht eine **Queue Policy**, die dem Topic `sqs:SendMessage` erlaubt. Ohne Policy kommt nichts an, und es gibt keine Fehlermeldung beim Senden.

## Schritte in der Konsole
1. SNS → **Topics** → **Create topic** → **Standard**, Name `bestellungen-topic` → **Create topic**.
2. SQS → **Create queue** → **Standard**, Name `lager-queue` → **Create queue**. Dasselbe für `rechnung-queue`.
3. Einfachster Weg: In SQS die Queue `lager-queue` öffnen → **Subscribe to Amazon SNS topic** → `bestellungen-topic` wählen → **Save**. Die SQS-Konsole trägt dabei die Queue Policy selbst ein.
4. Dasselbe für `rechnung-queue`.
5. Kontrolle: Queue → Tab **Access policy**: Statement mit `sns.amazonaws.com` und der Topic-ARN.
6. Test: SNS → Topic → **Publish message**. Dann in beiden Queues **Send and receive messages** → **Poll for messages**.

Legst du das Abo stattdessen in der SNS-Konsole an (**Create subscription**, Protocol **Amazon SQS**), musst du die Queue Policy selbst setzen (Queue → **Edit** → **Access policy**).

## Schritte mit der CLI
```bash
REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. Topic
TOPIC_ARN=$(aws sns create-topic --name bestellungen-topic --query TopicArn --output text)

for QUEUE in lager-queue rechnung-queue; do
  # 2. Queue anlegen, URL und ARN holen
  URL=$(aws sqs create-queue --queue-name $QUEUE --query QueueUrl --output text)
  ARN=$(aws sqs get-queue-attributes --queue-url $URL \
    --attribute-names QueueArn --query Attributes.QueueArn --output text)

  # 3. Queue Policy: nur dieses Topic darf senden
  #    Policy ist ein JSON-String im Attribut "Policy", darum mit Python sauber erzeugen
  python3 - "$ARN" "$TOPIC_ARN" > policy-$QUEUE.json <<'PY'
import json, sys
queue_arn, topic_arn = sys.argv[1], sys.argv[2]
policy = {
    "Version": "2012-10-17",
    "Statement": [{
        "Effect": "Allow",
        "Principal": {"Service": "sns.amazonaws.com"},
        "Action": "sqs:SendMessage",
        "Resource": queue_arn,
        "Condition": {"ArnEquals": {"aws:SourceArn": topic_arn}}
    }]
}
print(json.dumps({"Policy": json.dumps(policy)}))
PY
  python3 -m json.tool policy-$QUEUE.json > /dev/null && echo "JSON ok"
  aws sqs set-queue-attributes --queue-url $URL --attributes file://policy-$QUEUE.json

  # 4. Queue am Topic abonnieren (gleiches Konto: sofort bestätigt)
  aws sns subscribe \
    --topic-arn $TOPIC_ARN \
    --protocol sqs \
    --notification-endpoint $ARN
done
```

Optional **Raw Message Delivery**: Ohne diese Einstellung steckt deine Nachricht im Feld `Message` eines SNS-JSON (mit `Type`, `TopicArn` usw.). Mit Raw kommt nur deine Nachricht in der Queue an:
```bash
aws sns set-subscription-attributes \
  --subscription-arn <Abo-ARN aus list-subscriptions-by-topic> \
  --attribute-name RawMessageDelivery \
  --attribute-value true
```

## Prüfen, ob es geht
```bash
aws sns list-subscriptions-by-topic --topic-arn $TOPIC_ARN \
  --query 'Subscriptions[].{Protokoll:Protocol,Ziel:Endpoint}'
aws sns publish --topic-arn $TOPIC_ARN --message '{"bestellung": "A-100"}'

for QUEUE in lager-queue rechnung-queue; do
  URL=$(aws sqs get-queue-url --queue-name $QUEUE --query QueueUrl --output text)
  aws sqs receive-message --queue-url $URL --wait-time-seconds 10 --query 'Messages[0].Body'
done
```
Erwartet: zwei Abos mit Protokoll `sqs`, in beiden Queues ein Body mit `"Type" : "Notification"` und deiner Nachricht im Feld `Message` (mit Raw Message Delivery: nur deine Nachricht).

## Typische Fehler
- Publish klappt, Queues bleiben leer → Queue Policy fehlt oder `aws:SourceArn` zeigt auf ein anderes Topic → Tab **Access policy** der Queue prüfen.
- Nur eine Queue bekommt etwas → zweites Abo fehlt oder zweite Policy fehlt.
- Policy mit `set-queue-attributes` gesetzt, danach fehlt eine frühere Regel → das Attribut `Policy` wird komplett ersetzt → alle Statements in eine Policy schreiben.
- Lambda an der Queue kann den Inhalt nicht lesen → ohne Raw Message Delivery ist die eigentliche Nachricht in `Message` verpackt → `json.loads(json.loads(body)["Message"])` oder Raw aktivieren.
- Verschlüsselte Queue mit eigenem KMS-Key → SNS braucht Rechte auf den Key in der Key Policy.

## Aufräumen
```bash
aws sns delete-topic --topic-arn $TOPIC_ARN
for QUEUE in lager-queue rechnung-queue; do
  aws sqs delete-queue --queue-url $(aws sqs get-queue-url --queue-name $QUEUE --query QueueUrl --output text)
done
```
Topic zuerst (löscht die Abos mit), dann die Queues.

## Passende Policys
- [SNS veröffentlichen](../../Policy/sqs-sns/sns-veroeffentlichen.md)
- [SQS senden und empfangen](../../Policy/sqs-sns/sqs-senden-empfangen.md)
- [Queue Policy für S3](../../Policy/sqs-sns/sqs-queue-policy-s3.md)
