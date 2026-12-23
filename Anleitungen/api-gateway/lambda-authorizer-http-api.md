[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda Authorizer für eine HTTP API

**Dienst:** API Gateway (HTTP API), Lambda · **Stichwörter:** lambda authorizer, custom authorizer, token prüfen, isAuthorized, simple response, authorizer payload format 2.0, 401 unauthorized, 403 forbidden, 500, authorizerResultTtlInSeconds

## Ziel
Eine Lambda-Funktion `api-waechter` prüft den Header `Authorization`. Nur mit richtigem Token kommt die Anfrage zu `GET /bestellungen`.

## Voraussetzungen
HTTP API `bestellungen-api` mit Route `GET /bestellungen`: [HTTP API mit Lambda](http-api-mit-lambda.md).

## Schritte in der Konsole
1. Lambda → **Create function** → Name `api-waechter`, Runtime Python 3.14 → Code unten einfügen → **Deploy**.
2. **Configuration** → **Environment variables** → **Edit** → `TOKEN` mit deinem Token → **Save**.
3. API Gateway → `bestellungen-api` → **Authorization** → **Manage authorizers** → **Create**.
4. Typ **Lambda**, Name `waechter`, Funktion `api-waechter`, Payload format **2.0**, Response mode **Simple**.
5. Identity source `$request.header.Authorization` → **Create**.
6. **Authorization** → Route `GET /bestellungen` → `waechter` wählen → **Attach authorizer**.

## Schritte mit der CLI
Code `waechter.py`:
```python
import hmac
import os


def lambda_handler(event, context):
    token = event["headers"].get("authorization", "")
    ok = hmac.compare_digest(token.encode(), os.environ["TOKEN"].encode())
    return {"isAuthorized": ok, "context": {"benutzer": "kunde-a"}}
```
```bash
REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. Rolle für die Funktion
cat > trust.json <<'EOF'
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
ROLLE_ARN=$(aws iam create-role --role-name api-waechter-rolle \
  --assume-role-policy-document file://trust.json --query Role.Arn --output text)
aws iam attach-role-policy --role-name api-waechter-rolle \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
sleep 10

# 2. Funktion mit zufälligem Token
TOKEN=$(aws secretsmanager get-random-password --password-length 40 \
  --exclude-punctuation --query RandomPassword --output text)
zip waechter.zip waechter.py
FN_ARN=$(aws lambda create-function --function-name api-waechter \
  --runtime python3.14 --handler waechter.lambda_handler --role $ROLLE_ARN \
  --zip-file fileb://waechter.zip --environment "Variables={TOKEN=$TOKEN}" \
  --query FunctionArn --output text)

# 3. Authorizer anlegen
API_ID=$(aws apigatewayv2 get-apis \
  --query "Items[?Name=='bestellungen-api'].ApiId" --output text)
AUTH_ID=$(aws apigatewayv2 create-authorizer --api-id $API_ID \
  --name waechter --authorizer-type REQUEST \
  --identity-source '$request.header.Authorization' \
  --authorizer-uri arn:aws:apigateway:$REGION:lambda:path/2015-03-31/functions/$FN_ARN/invocations \
  --authorizer-payload-format-version 2.0 --enable-simple-responses \
  --query AuthorizerId --output text)

# 4. API Gateway darf die Funktion aufrufen
aws lambda add-permission --function-name api-waechter \
  --statement-id apigw-waechter --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:$REGION:$KONTO:$API_ID/authorizers/$AUTH_ID"

# 5. An die Route hängen
ROUTE_ID=$(aws apigatewayv2 get-routes --api-id $API_ID \
  --query "Items[?RouteKey=='GET /bestellungen'].RouteId" --output text)
aws apigatewayv2 update-route --api-id $API_ID --route-id $ROUTE_ID \
  --authorization-type CUSTOM --authorizer-id $AUTH_ID
```
Produktiv gehört das Token in den Secrets Manager: [Lambda liest Secret](../secrets-manager/aufgaben/lambda-liest-secret.md).

## Prüfen, ob es geht
```bash
URL="https://$API_ID.execute-api.$REGION.amazonaws.com/bestellungen"
curl -s -o /dev/null -w '%{http_code}\n' "$URL"                             # 401
curl -s -o /dev/null -w '%{http_code}\n' -H 'Authorization: falsch' "$URL"  # 403
curl -s -o /dev/null -w '%{http_code}\n' -H "Authorization: $TOKEN" "$URL"  # 200
```

## Typische Fehler
- `500` → `add-permission` fehlt oder die Antwort hat das falsche Format → Schritt 4 prüfen, Lambda-Log lesen.
- `401` trotz Token → Header fehlt oder heisst anders als die Identity source.
- Änderung wirkt nicht → Stage ohne Auto-Deploy → `aws apigatewayv2 create-deployment`.

## Aufräumen
```bash
aws apigatewayv2 update-route --api-id $API_ID --route-id $ROUTE_ID --authorization-type NONE
aws apigatewayv2 delete-authorizer --api-id $API_ID --authorizer-id $AUTH_ID
aws lambda delete-function --function-name api-waechter
aws logs delete-log-group --log-group-name /aws/lambda/api-waechter
aws iam detach-role-policy --role-name api-waechter-rolle \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam delete-role --role-name api-waechter-rolle
rm waechter.zip trust.json
```

## Mehr dazu
- [AWS: Lambda Authorizer für HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-lambda-authorizer.html)
- [JWT Authorizer mit Cognito](jwt-authorizer-mit-cognito.md)
- [Policy: Lambda-Aufruf durch API Gateway](../../Policy/lambda/lambda-aufruf-durch-api-gateway.md)
