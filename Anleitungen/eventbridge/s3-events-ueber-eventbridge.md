[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# S3: Mail bei Hochladen und Löschen über EventBridge

**Dienst:** EventBridge, S3, SNS · **Stichwörter:** eventbridge, s3, object created, object deleted, upload, löschen, hochladen, event notification, eventbridgeconfiguration, mail, sns, prefix, suffix, dateigrösse

## Ziel
Mail, sobald im Bucket unter `rechnungen/` eine Datei hochgeladen oder gelöscht wird.

## Voraussetzungen
Ein Postfach, in dem du die Bestätigungsmail anklicken kannst.

## Schritte in der Konsole
1. **SNS → Topics → Create topic**: **Standard**, Name `s3-meldung`. Darin **Create subscription**, Protocol **Email**, Mail bestätigen.
2. **S3 → Create bucket**. Im Bucket **Properties → Event notifications → Amazon EventBridge → Edit → On → Save changes**.
3. **EventBridge → Event buses → default → Rules → Create rule → Advanced Builder**.
4. Name `s3-rechnungen`, **Rule with an event pattern** → **Next**.
5. **Custom pattern (JSON editor)**, Inhalt von `pattern.json` (unten) mit deinem Bucketnamen einfügen → **Next**.
6. **AWS service → SNS topic** → `s3-meldung` → **Next** bis **Create rule**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
MAIL=kontakt@example.com   # deine Adresse
BUCKET=rechnungen-$KONTO

# 1. Bucket mit EventBridge
aws s3 mb s3://$BUCKET
aws s3api put-bucket-notification-configuration --bucket $BUCKET \
  --notification-configuration '{"EventBridgeConfiguration": {}}'

# 2. Topic, Abo, Topic Policy
TOPIC_ARN=$(aws sns create-topic --name s3-meldung --query TopicArn --output text)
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

# 3. Regel
cat > pattern.json <<EOF
{
  "source": ["aws.s3"],
  "detail-type": ["Object Created", "Object Deleted"],
  "detail": {
    "bucket": { "name": ["$BUCKET"] },
    "object": { "key": [{ "prefix": "rechnungen/" }] }
  }
}
EOF
aws events put-rule --name s3-rechnungen --event-pattern file://pattern.json
aws events put-targets --rule s3-rechnungen --targets "Id"="1","Arn"="$TOPIC_ARN"
```
Achtung: `put-bucket-notification-configuration` ersetzt bei einem bestehenden Bucket alle bisherigen Benachrichtigungen.

Andere Filter für `object`:
- nur PDF: `"key": [{ "suffix": ".pdf" }]`
- nur über 1 MB: `"size": [{ "numeric": [">", 1048576] }]`

## Prüfen, ob es geht
Nach dem Einschalten etwa 5 Minuten warten.
```bash
echo test > test.txt
aws s3 cp test.txt s3://$BUCKET/rechnungen/test.txt
aws s3 rm s3://$BUCKET/rechnungen/test.txt
```
Erwartet: zwei Mails, eine mit `Object Created`, eine mit `Object Deleted`.

## Typische Fehler
- Nichts kommt → EventBridge am Bucket nicht eingeschaltet oder noch keine 5 Minuten vorbei.
- Regel trifft nie → `detail-type` heisst `Object Created`, nicht `ObjectCreated:Put`.
- Regel löst aus, keine Mail → Abo nicht bestätigt oder Topic Policy fehlt.
- Endlosschleife → Ziel schreibt in denselben Prefix. Anderen Prefix oder Bucket nehmen.

## Aufräumen
```bash
aws events remove-targets --rule s3-rechnungen --ids 1
aws events delete-rule --name s3-rechnungen
aws sns delete-topic --topic-arn $TOPIC_ARN
aws s3 rb s3://$BUCKET --force
```

## Mehr dazu
- [AWS: EventBridge für S3 einschalten](https://docs.aws.amazon.com/AmazonS3/latest/userguide/enable-event-notifications-eventbridge.html)
- [AWS: Alle S3-Ereignisse](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ev-mapping-troubleshooting.html)
- [Mail lesbar machen](input-transformer-lesbare-nachricht.md)
