[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Ablauf aller Zertifikate mit EventBridge melden

**Dienst:** ACM, EventBridge, SNS · **Stichwörter:** acm, eventbridge, ACM Certificate Approaching Expiration, ACM Certificate Expired, Renewal Action Required, aws.acm, DaysBeforeExpiry, put-account-configuration, sns, mail, ablauf

## Ziel
Eine Regel meldet per Mail jedes Zertifikat der Region, das bald abläuft. ACM schickt den Event täglich: ab 45 Tagen vorher bei importierten, ab 30 Tagen bei öffentlichen Zertifikaten.

## Voraussetzungen
Regel und Zertifikate in derselben Region. Für CloudFront-Zertifikate alles in `us-east-1` nochmals anlegen.

## Schritte in der Konsole
1. SNS → **Create topic** → **Standard**, Name `acm-meldungen` → **Create topic**.
2. **Create subscription** → **Email**, deine Adresse → **Create subscription** → Link in der Mail anklicken.
3. EventBridge → **Rules** → **Create rule** → Name `acm-ablauf`, Event bus **default**, **Rule with an event pattern** → **Next**.
4. **Custom pattern (JSON editor)** → JSON aus Schritt 3 der CLI einfügen → **Next**.
5. Target **AWS service** → **SNS topic** → `acm-meldungen` → **Next** → **Next**.
6. **Create rule**. Die Konsole setzt die Rechte am Topic.

Zeitpunkt ändern: Certificate Manager → **Settings** → **Expiration events**.

## Schritte mit der CLI
```bash
REGION=eu-central-1
MAIL=admin@example.com

# 1. Topic und Mail-Abo. Danach den Link in der Mail anklicken
TOPIC_ARN=$(aws sns create-topic --region $REGION --name acm-meldungen \
  --query TopicArn --output text)
aws sns subscribe --region $REGION --topic-arn $TOPIC_ARN \
  --protocol email --notification-endpoint $MAIL

# 2. EventBridge darf ins Topic schreiben
cat > topic-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EventBridgeDarfSenden",
      "Effect": "Allow",
      "Principal": { "Service": "events.amazonaws.com" },
      "Action": "sns:Publish",
      "Resource": "$TOPIC_ARN"
    }
  ]
}
EOF
aws sns set-topic-attributes --region $REGION --topic-arn $TOPIC_ARN \
  --attribute-name Policy --attribute-value file://topic-policy.json

# 3. Regel. "Available" kommt bei jedem Import und dient hier als Test
cat > pattern.json <<'EOF'
{
  "source": ["aws.acm"],
  "detail-type": [
    "ACM Certificate Approaching Expiration",
    "ACM Certificate Expired",
    "ACM Certificate Renewal Action Required",
    "ACM Certificate Available"
  ]
}
EOF
aws events put-rule --region $REGION --name acm-ablauf --event-pattern file://pattern.json

# 4. Ziel
aws events put-targets --region $REGION --rule acm-ablauf \
  --targets Id=sns,Arn=$TOPIC_ARN

# 5. Optional: schon 60 Tage vorher melden
aws acm put-account-configuration --region $REGION \
  --expiry-events DaysBeforeExpiry=60 --idempotency-token ablauf60
```

## Prüfen, ob es geht
```bash
# Testzertifikat importieren, 10 Tage gültig
openssl req -x509 -newkey rsa:2048 -nodes -days 10 \
  -keyout test-key.pem -out test.pem -subj "/CN=test.example.com"
TEST_ARN=$(aws acm import-certificate --region $REGION \
  --certificate fileb://test.pem --private-key fileb://test-key.pem \
  --query CertificateArn --output text)
```
Erwartet: Mail mit `"detail-type":"ACM Certificate Available"`. Innerhalb eines Tages folgt `ACM Certificate Approaching Expiration` mit `DaysToExpiry`.

## Typische Fehler
- Keine Mail → Abo nicht bestätigt oder Topic Policy fehlt → Schritt 1 und 2 prüfen.
- Regel feuert nicht → falsche Region.
- Kein `Expired` bei importierten Zertifikaten → diesen Event gibt es dort nicht → auf `Approaching Expiration` achten.
- `put-events` mit `aws.acm` als Test geht nicht → Quellen mit `aws.` sind reserviert → Testzertifikat importieren.

## Aufräumen
```bash
aws acm delete-certificate --region $REGION --certificate-arn $TEST_ARN
aws events remove-targets --region $REGION --rule acm-ablauf --ids sns
aws events delete-rule --region $REGION --name acm-ablauf
aws sns delete-topic --region $REGION --topic-arn $TOPIC_ARN
# Nur wenn Schritt 5 gemacht: zurück auf 45 Tage
aws acm put-account-configuration --region $REGION \
  --expiry-events DaysBeforeExpiry=45 --idempotency-token ablauf45
rm -f test-key.pem test.pem topic-policy.json pattern.json
```

## Mehr dazu
- [AWS: ACM-Events in EventBridge](https://docs.aws.amazon.com/acm/latest/userguide/supported-events.html)
- [Policy: EventBridge darf ins Topic](../../Policy/sqs-sns/sns-topic-policy-eventbridge.md)
- [Regel mit Event Pattern](../eventbridge/regel-mit-event-pattern.md)
