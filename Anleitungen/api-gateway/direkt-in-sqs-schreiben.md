[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# API Gateway schreibt direkt in SQS

**Dienst:** API Gateway (HTTP API), SQS · **Stichwörter:** sqs, SQS-SendMessage, first-class integration, ohne lambda, aws service integration, integration-subtype, credentials-arn, queue, entkoppeln, MessageBody

## Ziel
`POST /bestellungen` legt den Body als Nachricht in die Queue `bestellungen-queue`. Ohne Lambda dazwischen.

## Voraussetzungen
Keine. Queue, Rolle und API werden hier angelegt.

## Schritte in der Konsole
1. SQS → **Create queue** → **Standard**, Name `bestellungen-queue` → **Create queue**. URL und ARN notieren.
2. IAM → **Roles** → **Create role** → **Custom trust policy** → `trust.json` von unten einfügen → **Next** → **Next** → Name `apigw-sqs-rolle` → **Create role**.
3. Rolle öffnen → **Add permissions** → **Create inline policy** → **JSON** → `sqs-policy.json` von unten mit der ARN der Queue → **Next** → Name `sqs-senden` → **Create policy**. ARN der Rolle notieren.
4. API Gateway → **Create API** → **HTTP API** → **Build** → Name `sqs-api` → dreimal **Next** → **Create**.
5. **Routes** → **Create** → `POST` `/bestellungen` → **Create**.
6. **Integrations** → **Manage integrations** → **Create** → Route `POST /bestellungen` wählen.
7. Integration type **Amazon SQS**, Aktion **SendMessage**.
8. `QueueUrl` = URL der Queue, `MessageBody` = `$request.body`, Rolle = ARN von `apigw-sqs-rolle` → **Create**.

## Schritte mit der CLI
```bash
REGION=eu-central-1

# 1. Queue
QUEUE_URL=$(aws sqs create-queue --queue-name bestellungen-queue \
  --query QueueUrl --output text)
QUEUE_ARN=$(aws sqs get-queue-attributes --queue-url $QUEUE_URL \
  --attribute-names QueueArn --query Attributes.QueueArn --output text)

# 2. Rolle für API Gateway
cat > trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "apigateway.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
cat > sqs-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "sqs:SendMessage", "Resource": "$QUEUE_ARN" }
  ]
}
EOF
ROLLE_ARN=$(aws iam create-role --role-name apigw-sqs-rolle \
  --assume-role-policy-document file://trust.json --query Role.Arn --output text)
aws iam put-role-policy --role-name apigw-sqs-rolle \
  --policy-name sqs-senden --policy-document file://sqs-policy.json
sleep 10

# 3. API
API_ID=$(aws apigatewayv2 create-api --name sqs-api --protocol-type HTTP \
  --query ApiId --output text)

# 4. Integration. Payload-Version ist hier 1.0
cat > params.json <<EOF
{ "QueueUrl": "$QUEUE_URL", "MessageBody": "\$request.body" }
EOF
INT_ID=$(aws apigatewayv2 create-integration --api-id $API_ID \
  --integration-type AWS_PROXY --integration-subtype SQS-SendMessage \
  --payload-format-version 1.0 --credentials-arn $ROLLE_ARN \
  --request-parameters file://params.json \
  --query IntegrationId --output text)

# 5. Route und Stage
aws apigatewayv2 create-route --api-id $API_ID \
  --route-key "POST /bestellungen" --target integrations/$INT_ID
aws apigatewayv2 create-stage --api-id $API_ID --stage-name '$default' --auto-deploy
```
Wer diese Schritte ausführt, braucht auch `iam:PassRole` auf `apigw-sqs-rolle`: [Policy](../../Policy/iam/iam-passrole.md).

## Prüfen, ob es geht
```bash
curl -i -X POST "https://$API_ID.execute-api.$REGION.amazonaws.com/bestellungen" \
  -H 'content-type: application/json' -d '{"artikel":"A-100"}'

aws sqs receive-message --queue-url $QUEUE_URL --wait-time-seconds 10 \
  --query 'Messages[].Body'
```
Erwartet: `200`, danach steht `{"artikel":"A-100"}` in der Queue.

## Typische Fehler
- `500` oder «AccessDenied» gleich nach dem Anlegen → Rolle noch nicht bereit → kurz warten.
- Bleibt es dabei → Trust Policy und `sqs:SendMessage` prüfen, Grund steht in den [Access Logs](access-logs-einschalten.md).
- `400` → Body ist leer → SQS nimmt keine leeren Nachrichten.
- FIFO-Queue → zusätzlich `MessageGroupId` in `params.json`.

## Aufräumen
```bash
aws apigatewayv2 delete-api --api-id $API_ID
aws iam delete-role-policy --role-name apigw-sqs-rolle --policy-name sqs-senden
aws iam delete-role --role-name apigw-sqs-rolle
aws sqs delete-queue --queue-url $QUEUE_URL
rm trust.json sqs-policy.json params.json
```

## Mehr dazu
- [AWS: AWS-Dienste direkt anbinden](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-aws-services.html)
- [AWS: Parameter pro Dienst](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-aws-services-reference.html)
- [Trust Policy für API Gateway](../../Policy/vertrauen/trust-api-gateway.md)
- [Lambda liest aus der Queue](../lambda/sqs-trigger.md)
