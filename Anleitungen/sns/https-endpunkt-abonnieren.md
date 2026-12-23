[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# HTTPS-Endpunkt an ein SNS-Topic hängen

**Dienst:** SNS, Lambda · **Stichwörter:** sns, https, webhook, endpoint, SubscriptionConfirmation, SubscribeURL, PendingConfirmation, confirm-subscription, function url, x-amz-sns-message-type

## Ziel
SNS schickt jede Nachricht per HTTPS an eine Adresse. Als Empfänger dient hier eine Lambda mit Function URL, die das Abo selbst bestätigt.

## Voraussetzungen
Mit eigenem Webserver und öffentlichem Zertifikat brauchst du nur Schritt 1 und 5. Die Function URL ist öffentlich.

## Schritte in der Konsole
Der Empfänger muss schon laufen (eigener Server oder Schritte 2 bis 4 der CLI).

1. SNS → **Topics** → Topic öffnen → **Create subscription**.
2. Protocol **HTTPS**.
3. Endpoint: volle Adresse, z. B. `https://hook.example.com/sns` → **Create subscription**.
4. Bestätigt der Endpunkt nicht selbst: `SubscribeURL` aus der empfangenen Nachricht im Browser öffnen.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1

# 1. Topic
TOPIC_ARN=$(aws sns create-topic --name webhook-topic --query TopicArn --output text)

# 2. Empfänger: bestätigt das Abo und schreibt Nachrichten ins Log
cat > lambda_function.py <<'EOF'
import base64
import json
import os
import urllib.request


def lambda_handler(event, context):
    body = event.get("body") or "{}"
    if event.get("isBase64Encoded"):
        body = base64.b64decode(body).decode()
    daten = json.loads(body)

    if daten.get("TopicArn") != os.environ["TOPIC_ARN"]:
        return {"statusCode": 403}

    if daten["Type"] == "SubscriptionConfirmation":
        url = daten["SubscribeURL"]
        if not url.startswith("https://sns.eu-central-1.amazonaws.com/"):
            return {"statusCode": 403}
        urllib.request.urlopen(url, timeout=5).read()
        print("Abo bestaetigt")
    elif daten["Type"] == "Notification":
        print("Nachricht:", daten["Message"])
    return {"statusCode": 200}
EOF
zip funktion.zip lambda_function.py

# 3. Rolle und Funktion
cat > trust-lambda.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "lambda.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
ROLLE_ARN=$(aws iam create-role --role-name sns-webhook-rolle \
  --assume-role-policy-document file://trust-lambda.json --query Role.Arn --output text)
aws iam attach-role-policy --role-name sns-webhook-rolle \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
sleep 10
aws lambda create-function --function-name sns-webhook \
  --runtime python3.14 --handler lambda_function.lambda_handler \
  --role "$ROLLE_ARN" --zip-file fileb://funktion.zip --timeout 10 \
  --environment "Variables={TOPIC_ARN=$TOPIC_ARN}"
aws lambda wait function-active-v2 --function-name sns-webhook

# 4. Öffentliche Function URL (braucht beide Berechtigungen)
URL=$(aws lambda create-function-url-config --function-name sns-webhook \
  --auth-type NONE --query FunctionUrl --output text)
aws lambda add-permission --function-name sns-webhook --statement-id url-oeffentlich \
  --action lambda:InvokeFunctionUrl --principal '*' --function-url-auth-type NONE
aws lambda add-permission --function-name sns-webhook --statement-id aufruf-ueber-url \
  --action lambda:InvokeFunction --principal '*' --invoked-via-function-url
sleep 10

# 5. Abonnieren
aws sns subscribe --topic-arn "$TOPIC_ARN" --protocol https --notification-endpoint "$URL"
```
Der Code prüft nur die Topic-ARN. Für den echten Betrieb zusätzlich die [Signatur prüfen](https://docs.aws.amazon.com/sns/latest/dg/sns-verify-signature-of-message.html).

## Prüfen, ob es geht
```bash
sleep 15
aws sns list-subscriptions-by-topic --topic-arn "$TOPIC_ARN" \
  --query 'Subscriptions[].SubscriptionArn'
aws sns publish --topic-arn "$TOPIC_ARN" --message "hallo webhook"
sleep 15
aws logs tail /aws/lambda/sns-webhook --since 5m
```
Erwartet: eine echte ARN statt `PendingConfirmation`, im Log `Abo bestaetigt` und `Nachricht: hallo webhook`.

## Typische Fehler
- Abo bleibt `PendingConfirmation` → Endpunkt ruft `SubscribeURL` nicht auf → URL aus der Nachricht von Hand öffnen.
- Es kommt gar nichts an → Zertifikat ist selbst signiert → öffentliches Zertifikat nehmen.
- Function URL antwortet 403 → eine der beiden Berechtigungen aus Schritt 4 fehlt.
- Nachricht kommt mehrmals → Endpunkt antwortet nicht innert 15 Sekunden oder mit 5xx → sofort mit 200 antworten, erst danach arbeiten.

## Aufräumen
```bash
aws sns delete-topic --topic-arn "$TOPIC_ARN"
aws lambda delete-function-url-config --function-name sns-webhook
aws lambda delete-function --function-name sns-webhook
aws logs delete-log-group --log-group-name /aws/lambda/sns-webhook
aws iam detach-role-policy --role-name sns-webhook-rolle \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam delete-role --role-name sns-webhook-rolle
rm -f lambda_function.py funktion.zip trust-lambda.json
```

## Mehr dazu
- [AWS: Endpunkt vorbereiten](https://docs.aws.amazon.com/sns/latest/dg/SendMessageToHttp.prepare.html)
- [AWS: Rechte für Function URLs](https://docs.aws.amazon.com/lambda/latest/dg/urls-auth.html)
- [Function URL](../lambda/function-url.md)
