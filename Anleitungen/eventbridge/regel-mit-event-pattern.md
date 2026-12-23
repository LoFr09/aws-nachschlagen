[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# EventBridge-Regel mit Event Pattern (Beispiel: S3-Upload an SQS)

**Dienst:** EventBridge, S3, SQS · **Stichwörter:** eventbridge, regel, rule, event pattern, ereignismuster, s3 object created, aws.s3, detail-type, put-rule, put-targets, test-event-pattern, queue policy, eventbridge auf bucket aktivieren

## Ziel
Wird in den Bucket `firma-reports` eine Datei unter `eingang/` hochgeladen, schickt EventBridge das Ereignis in die Queue `s3-ereignisse-queue`. Das Muster lässt sich auf andere Quellen übertragen (z. B. EC2-Statuswechsel).

## Voraussetzungen
- Bucket `firma-reports` existiert.
- Queue `s3-ereignisse-queue` existiert (Standard): [Queue mit Dead-Letter Queue](../sqs/queue-mit-dead-letter-queue.md).
- S3 schickt Ereignisse **nur** an EventBridge, wenn das am Bucket eingeschaltet ist. Das ist pro Bucket einzeln.

## Event Pattern
```json
{
  "source": ["aws.s3"],
  "detail-type": ["Object Created"],
  "detail": {
    "bucket": { "name": ["firma-reports"] },
    "object": { "key": [{ "prefix": "eingang/" }] }
  }
}
```
Regeln: Werte stehen immer in einer Liste `[...]`. Mehrere Werte in einer Liste = ODER. Mehrere Felder = UND. Gross-/Kleinschreibung zählt. Die Feldnamen stammen aus dem Ereignis selbst (bei S3: `detail.bucket.name`, `detail.object.key`).

## Schritte in der Konsole
1. S3 → `firma-reports` → **Properties** → **Event notifications** → bei **Amazon EventBridge** auf **Edit** → **On** → **Save changes**.
2. Amazon EventBridge → **Rules** → **Create rule**. Name `s3-upload-an-queue`, Event bus `default`, Rule type **Rule with an event pattern** → Next.
3. Event source **AWS events or EventBridge partner events**. Beim Pattern entweder über die Auswahl (AWS service **S3**, Event type **Object Created**, bestimmter Bucket) oder **Custom pattern (JSON editor)** und das JSON oben einfügen. Mit **Test pattern** gegen ein Beispiel-Ereignis prüfen.
4. Target **AWS service** → **SQS queue** → `s3-ereignisse-queue`.
5. Durchklicken → **Create rule**.
6. Queue → Tab **Access policy** kontrollieren: Statement mit `events.amazonaws.com` und `sqs:SendMessage`. Fehlt es, wie unten setzen.

## Schritte mit der CLI
```bash
BUCKET=firma-reports
REGEL=s3-upload-an-queue

# 1. EventBridge am Bucket einschalten.
#    ACHTUNG: ersetzt die ganze Notification-Konfiguration (z. B. einen Lambda-Trigger).
#    Vorher sichern und bei Bedarf zusammenführen:
aws s3api get-bucket-notification-configuration --bucket $BUCKET > notification-alt.json
aws s3api put-bucket-notification-configuration \
  --bucket $BUCKET \
  --notification-configuration '{"EventBridgeConfiguration": {}}'

# 2. Pattern als Datei und prüfen
cat > pattern.json <<'EOF'
{
  "source": ["aws.s3"],
  "detail-type": ["Object Created"],
  "detail": {
    "bucket": { "name": ["firma-reports"] },
    "object": { "key": [{ "prefix": "eingang/" }] }
  }
}
EOF
python3 -m json.tool pattern.json > /dev/null && echo "JSON ok"

# 3. Regel anlegen, ARN merken
REGEL_ARN=$(aws events put-rule \
  --name $REGEL \
  --event-pattern file://pattern.json \
  --state ENABLED \
  --query RuleArn --output text)

# 4. Queue holen
QUEUE_URL=$(aws sqs get-queue-url --queue-name s3-ereignisse-queue --query QueueUrl --output text)
QUEUE_ARN=$(aws sqs get-queue-attributes --queue-url $QUEUE_URL \
  --attribute-names QueueArn --query Attributes.QueueArn --output text)

# 5. Queue Policy: nur diese Regel darf senden (ersetzt eine bestehende Queue Policy!)
python3 - "$QUEUE_ARN" "$REGEL_ARN" > queue-policy.json <<'PY'
import json, sys
queue_arn, regel_arn = sys.argv[1], sys.argv[2]
policy = {
    "Version": "2012-10-17",
    "Statement": [{
        "Effect": "Allow",
        "Principal": {"Service": "events.amazonaws.com"},
        "Action": "sqs:SendMessage",
        "Resource": queue_arn,
        "Condition": {"ArnEquals": {"aws:SourceArn": regel_arn}}
    }]
}
print(json.dumps({"Policy": json.dumps(policy)}))
PY
python3 -m json.tool queue-policy.json > /dev/null && echo "JSON ok"
aws sqs set-queue-attributes --queue-url $QUEUE_URL --attributes file://queue-policy.json

# 6. Queue als Ziel
aws events put-targets --rule $REGEL --targets "Id"="1","Arn"="$QUEUE_ARN"
```

Lambda als Ziel statt Queue: statt Schritt 5 `aws lambda add-permission ... --principal events.amazonaws.com --source-arn $REGEL_ARN`, siehe [EventBridge: Zeitplan anlegen](regel-mit-zeitplan.md).

## Prüfen, ob es geht
Pattern ohne AWS-Aufruf auf ein Beispiel prüfen (Felder `id`, `account`, `source`, `time`, `region`, `resources`, `detail-type` sind Pflicht):
```bash
cat > beispiel-event.json <<'EOF'
{
  "id": "1",
  "account": "111122223333",
  "source": "aws.s3",
  "time": "2026-12-01T10:00:00Z",
  "region": "eu-central-1",
  "resources": ["arn:aws:s3:::firma-reports"],
  "detail-type": "Object Created",
  "detail": {
    "bucket": { "name": "firma-reports" },
    "object": { "key": "eingang/test.csv" }
  }
}
EOF
python3 -m json.tool beispiel-event.json > /dev/null && echo "JSON ok"
aws events test-event-pattern --event-pattern file://pattern.json --event file://beispiel-event.json
```
Erwartet: `"Result": true`.

Echter Test:
```bash
echo test > test.csv
aws s3 cp test.csv s3://firma-reports/eingang/test.csv
aws sqs receive-message --queue-url $QUEUE_URL --wait-time-seconds 20 --query 'Messages[0].Body'
```
Erwartet: Body mit `"detail-type":"Object Created"` und dem Key.

## Typische Fehler
- Regel zeigt nie `Invocations` → EventBridge am Bucket nicht eingeschaltet, oder Pattern passt nicht (z. B. `"Object created"` statt `"Object Created"`, Wert nicht in `[...]`) → `test-event-pattern` laufen lassen.
- Regel feuert (`Invocations`), aber Queue bleibt leer, `FailedInvocations` steigt → Queue Policy fehlt oder `aws:SourceArn` zeigt auf andere Regel.
- Nach Schritt 1 funktioniert ein bestehender Lambda-Trigger am Bucket nicht mehr → Notification-Konfiguration wurde ersetzt → aus `notification-alt.json` die alte Konfiguration plus `"EventBridgeConfiguration": {}` zusammen setzen.
- Regel auf eigenem Event Bus angelegt → AWS-Dienste wie S3 schicken an den Bus `default`.

## Aufräumen
```bash
aws events remove-targets --rule s3-upload-an-queue --ids 1
aws events delete-rule --name s3-upload-an-queue
aws s3api put-bucket-notification-configuration --bucket firma-reports --notification-configuration '{}'
```
Zuerst Targets, dann Regel. Queue: [Queue mit Dead-Letter Queue](../sqs/queue-mit-dead-letter-queue.md).

## Passende Policys
- [Vertrauen für EventBridge](../../Policy/vertrauen/trust-eventbridge.md)
- [Lambda-Aufruf durch EventBridge](../../Policy/lambda/lambda-aufruf-durch-eventbridge.md)
- [SNS-Topic-Policy für EventBridge](../../Policy/sqs-sns/sns-topic-policy-eventbridge.md)
- [SQS senden und empfangen](../../Policy/sqs-sns/sqs-senden-empfangen.md)
