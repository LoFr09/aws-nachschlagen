[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# SNS-Topic mit E-Mail-Abo anlegen

**Dienst:** SNS · **Stichwörter:** sns, topic, subscription, abo, e-mail, email, benachrichtigung, publish, pending confirmation, bestätigen, alarm benachrichtigung, notification

## Ziel
Topic `bestellungen-alarm` anlegen, eine E-Mail-Adresse abonnieren und eine Testnachricht schicken.

## Voraussetzungen
Zugang zum E-Mail-Postfach, das abonniert wird. Ein E-Mail-Abo ist erst aktiv, wenn jemand den Link in der Bestätigungsmail anklickt. Das geht nicht per CLI.

## Schritte in der Konsole
1. Amazon SNS → **Topics** → **Create topic**.
2. Type **Standard**, Name `bestellungen-alarm` → **Create topic**.
3. Im Topic **Create subscription** → Protocol **Email**, Endpoint = E-Mail-Adresse → **Create subscription**.
4. Im Postfach die Mail «AWS Notification - Subscription Confirmation» öffnen und **Confirm subscription** klicken.
5. Test: Topic → **Publish message** → Subject und Message eintragen → **Publish message**.

## Schritte mit der CLI
```bash
# 1. Topic anlegen (gibt es das Topic schon, kommt dieselbe ARN zurück)
TOPIC_ARN=$(aws sns create-topic --name bestellungen-alarm --query TopicArn --output text)
echo $TOPIC_ARN

# 2. E-Mail abonnieren (Adresse ersetzen)
aws sns subscribe \
  --topic-arn $TOPIC_ARN \
  --protocol email \
  --notification-endpoint ops@example.com

# 3. Bestätigungsmail im Postfach anklicken, dann:
aws sns publish \
  --topic-arn $TOPIC_ARN \
  --subject "Test" \
  --message "Testnachricht von bestellungen-alarm"
```

## Prüfen, ob es geht
```bash
aws sns list-subscriptions-by-topic --topic-arn $TOPIC_ARN \
  --query 'Subscriptions[].{Protokoll:Protocol,Ziel:Endpoint,Abo:SubscriptionArn}'
```
Erwartet: Abo mit einer echten ARN (`arn:aws:sns:eu-central-1:111122223333:bestellungen-alarm:...`). Steht statt einer ARN `PendingConfirmation` bzw. `pending confirmation`, ist die Mail noch nicht bestätigt. Nach `publish` kommt die Mail an.

## Typische Fehler
- Mail kommt nicht → Abo noch `PendingConfirmation` → Bestätigungslink klicken (auch im Spam-Ordner suchen).
- Bestätigungsmail kommt nicht → Tippfehler in der Adresse → Abo löschen und neu anlegen.
- Alarm oder EventBridge-Regel sendet an das Topic, aber nichts kommt → bei verschlüsseltem Topic oder fremdem Dienst fehlt die Topic-Policy → siehe «Passende Policys».
- `NotFound` bei `publish` → Topic-ARN aus anderer Region oder falsch kopiert.

## Aufräumen
```bash
aws sns delete-topic --topic-arn $TOPIC_ARN
```
Löscht auch die Abos des Topics.

## Passende Policys
- [SNS veröffentlichen](../../Policy/sqs-sns/sns-veroeffentlichen.md)
- [Topic-Policy für EventBridge](../../Policy/sqs-sns/sns-topic-policy-eventbridge.md)
- [Topic-Policy für S3](../../Policy/sqs-sns/sns-topic-policy-s3.md)
- [CloudWatch-Alarme](../../Policy/cloudwatch/cloudwatch-alarme.md)
