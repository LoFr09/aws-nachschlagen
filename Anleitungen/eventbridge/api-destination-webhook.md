[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Webhook aufrufen mit einer API Destination

**Dienst:** EventBridge · **Stichwörter:** eventbridge, api destination, webhook, http endpunkt, connection, api key, x-api-key, events:InvokeApiDestination, externer dienst, post, slack, https aufrufen

## Ziel
Jede neue Bestellung geht als HTTPS-POST mit API Key an einen fremden Dienst.

## Voraussetzungen
Ein öffentlicher HTTPS-Endpunkt, der in 5 Sekunden antwortet. Zum Testen reicht eine Lambda-Funktion mit [Function URL](../lambda/function-url.md) (Auth type **NONE**), die `print(event["body"])` ausführt.

## Schritte in der Konsole
1. **EventBridge → Integration → Connections → Create connection**, Name `webhook-verbindung`, Endpunkt öffentlich, Authorization type **API key**, Name `x-api-key`, Wert eintragen → **Create**.
2. **API destinations → Create API destination**: Name `bestell-webhook`, Endpunkt, HTTP method **POST**, Connection `webhook-verbindung` → **Create**.
3. **Event buses → default → Rules → Create rule → Advanced Builder**, Name `bestellung-an-webhook` → **Next**.
4. **Custom pattern (JSON editor)**, Inhalt von `pattern.json` (unten) einfügen → **Next**.
5. **EventBridge API destination** → `bestell-webhook`, neue Rolle anlegen lassen → **Next** bis **Create rule**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
ENDPUNKT=https://hooks.example.com/bestellung   # dein Endpunkt
# Key des Dienstes. Hier zum Testen ein erzeugter Wert.
API_KEY=$(aws secretsmanager get-random-password --exclude-punctuation \
  --password-length 32 --query RandomPassword --output text)

# 1. Connection (speichert den Key in Secrets Manager)
CONN_ARN=$(aws events create-connection --name webhook-verbindung \
  --authorization-type API_KEY \
  --auth-parameters "{\"ApiKeyAuthParameters\":{\"ApiKeyName\":\"x-api-key\",\"ApiKeyValue\":\"$API_KEY\"}}" \
  --query ConnectionArn --output text)

# 2. API Destination
ZIEL_ARN=$(aws events create-api-destination --name bestell-webhook \
  --connection-arn $CONN_ARN --invocation-endpoint $ENDPUNKT \
  --http-method POST --invocation-rate-limit-per-second 10 \
  --query ApiDestinationArn --output text)

# 3. Rolle für die Regel
cat > trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "events.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
aws iam create-role --role-name webhook-rolle --assume-role-policy-document file://trust.json
cat > rechte.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "events:InvokeApiDestination",
      "Resource": "arn:aws:events:eu-central-1:$KONTO:api-destination/bestell-webhook/*"
    }
  ]
}
EOF
aws iam put-role-policy --role-name webhook-rolle \
  --policy-name rechte --policy-document file://rechte.json
sleep 10

# 4. Regel
cat > pattern.json <<'EOF'
{
  "source": ["firma.webshop"],
  "detail-type": ["Bestellung erstellt"]
}
EOF
aws events put-rule --name bestellung-an-webhook --event-pattern file://pattern.json
aws events put-targets --rule bestellung-an-webhook \
  --targets "Id"="1","Arn"="$ZIEL_ARN","RoleArn"="arn:aws:iam::$KONTO:role/webhook-rolle"
```
Erwartet der Dienst ein eigenes Format, den [Input Transformer](input-transformer-lesbare-nachricht.md) ergänzen.

## Prüfen, ob es geht
```bash
aws events describe-connection --name webhook-verbindung --query ConnectionState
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
Erwartet: `AUTHORIZED`, und beim Endpunkt kommt ein POST mit der Bestellung an. Bei Lambda: `aws logs tail` auf die Log Group der Funktion.

## Typische Fehler
- Nichts kommt an, `FailedInvocations` steigt → Rolle ohne `events:InvokeApiDestination` oder `RoleArn` fehlt.
- Endpunkt antwortet 401 → Key oder Name des Headers falsch.
- Doppelte Aufrufe → Antwort dauert über 5 Sekunden, EventBridge versucht es erneut.
- Antwort 400 oder 404 → kein Retry, Event ist weg. [DLQ](regel-mit-dlq-und-retry.md) einrichten, dort steht der Grund.

## Aufräumen
```bash
aws events remove-targets --rule bestellung-an-webhook --ids 1
aws events delete-rule --name bestellung-an-webhook
aws events delete-api-destination --name bestell-webhook
aws events delete-connection --name webhook-verbindung
aws iam delete-role-policy --role-name webhook-rolle --policy-name rechte
aws iam delete-role --role-name webhook-rolle
```
Die Test-Funktion ebenfalls löschen.

## Mehr dazu
- [AWS: API Destinations](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-api-destinations.html)
- [AWS: Connection anlegen](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-target-connection-create.html)
