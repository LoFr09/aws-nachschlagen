[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# CORS einrichten (HTTP API und REST API)

**Dienst:** API Gateway · **Stichwörter:** cors, Access-Control-Allow-Origin, preflight, options, blocked by cors policy, Cross-Origin Request Blocked, enable cors, mock, gateway response, browser fehler

## Ziel
Die Webseite `https://www.example.com` darf die API im Browser aufrufen.

## Voraussetzungen
Eine der beiden APIs. Mach nur den Teil, der dazu passt:
- **HTTP API** [bestellungen-api](http-api-mit-lambda.md): API Gateway setzt die Header selbst.
- **REST API** [bestellungen-rest](rest-api-mit-methoden-und-stage.md) mit Stage `prod`: bei Lambda-Proxy muss auch die Lambda den Header mitgeben.

## Schritte in der Konsole
**HTTP API**
1. API öffnen → **CORS** → **Configure**.
2. Allow-Origin `https://www.example.com` → **Add**.
3. Allow-Methods `GET` und `POST` → je **Add**.
4. Allow-Headers `content-type` und `authorization` → je **Add**.
5. **Save**.

**REST API** (in der Konsole viel schneller als per CLI)
1. **Resources** → `/bestellungen` → **Enable CORS**.
2. Gateway responses 4XX und 5XX ankreuzen.
3. Methoden `GET`, `POST`, `OPTIONS` ankreuzen.
4. Allow-Origin `https://www.example.com` → **Save**.
5. Lambda öffnen → Header in die Antwort einbauen (Code unten) → **Deploy**.
6. API Gateway → **Deploy API** → Stage `prod` → **Deploy**.

## Schritte mit der CLI
**HTTP API**
```bash
API_ID=$(aws apigatewayv2 get-apis \
  --query "Items[?Name=='bestellungen-api'].ApiId" --output text)
cat > cors.json <<'EOF'
{
  "AllowOrigins": ["https://www.example.com"],
  "AllowMethods": ["GET", "POST"],
  "AllowHeaders": ["content-type", "authorization"],
  "MaxAge": 300
}
EOF
aws apigatewayv2 update-api --api-id $API_ID --cors-configuration file://cors.json
```

**REST API**
```bash
REST_ID=$(aws apigateway get-rest-apis \
  --query "items[?name=='bestellungen-rest'].id" --output text)
RES_ID=$(aws apigateway get-resources --rest-api-id $REST_ID \
  --query "items[?path=='/bestellungen'].id" --output text)

# 1. OPTIONS beantwortet API Gateway selbst (Mock = ohne Lambda)
aws apigateway put-method --rest-api-id $REST_ID --resource-id $RES_ID \
  --http-method OPTIONS --authorization-type NONE
cat > mock.json <<'EOF'
{ "application/json": "{\"statusCode\": 200}" }
EOF
aws apigateway put-integration --rest-api-id $REST_ID --resource-id $RES_ID \
  --http-method OPTIONS --type MOCK --passthrough-behavior NEVER \
  --request-templates file://mock.json

# 2. Drei Header erlauben, dann mit Werten füllen (innen einfache Anführungszeichen)
cat > header-an.json <<'EOF'
{
  "method.response.header.Access-Control-Allow-Origin": false,
  "method.response.header.Access-Control-Allow-Methods": false,
  "method.response.header.Access-Control-Allow-Headers": false
}
EOF
aws apigateway put-method-response --rest-api-id $REST_ID --resource-id $RES_ID \
  --http-method OPTIONS --status-code 200 --response-parameters file://header-an.json
cat > header-werte.json <<'EOF'
{
  "method.response.header.Access-Control-Allow-Origin": "'https://www.example.com'",
  "method.response.header.Access-Control-Allow-Methods": "'GET,POST,OPTIONS'",
  "method.response.header.Access-Control-Allow-Headers": "'Content-Type,Authorization,X-Api-Key'"
}
EOF
aws apigateway put-integration-response --rest-api-id $REST_ID --resource-id $RES_ID \
  --http-method OPTIONS --status-code 200 --response-parameters file://header-werte.json

# 3. Auch Fehler von API Gateway selbst mit Header schicken
cat > gw.json <<'EOF'
{ "gatewayresponse.header.Access-Control-Allow-Origin": "'https://www.example.com'" }
EOF
for TYP in DEFAULT_4XX DEFAULT_5XX; do
  aws apigateway put-gateway-response --rest-api-id $REST_ID \
    --response-type $TYP --response-parameters file://gw.json
done

# 4. Deployen
aws apigateway create-deployment --rest-api-id $REST_ID --stage-name prod
```
Lambda hinter der REST API, für jede Methode:
```python
import json


def lambda_handler(event, context):
    return {
        "statusCode": 200,
        "headers": {"Access-Control-Allow-Origin": "https://www.example.com"},
        "body": json.dumps({"bestellungen": []}),
    }
```

## Prüfen, ob es geht
```bash
# HTTP API
URL="https://$API_ID.execute-api.eu-central-1.amazonaws.com/bestellungen"
# REST API stattdessen:
# URL="https://$REST_ID.execute-api.eu-central-1.amazonaws.com/prod/bestellungen"

curl -si -X OPTIONS "$URL" -H 'Origin: https://www.example.com' \
  -H 'Access-Control-Request-Method: POST' | grep -i access-control
curl -si "$URL" -H 'Origin: https://www.example.com' | grep -i access-control
```
Erwartet: beide Male `access-control-allow-origin: https://www.example.com`.

## Typische Fehler
- OPTIONS geht, GET nicht → REST API mit Proxy: Header fehlt in der Lambda-Antwort.
- Origin stimmt nicht → `https://`, kein Schrägstrich am Ende, `www` beachten.
- CORS-Fehler verdeckt einen anderen Fehler → mit `curl -i` den echten Statuscode ansehen.
- REST API unverändert → nicht deployt → **Deploy API**.
- OPTIONS gibt `401` → `$default`-Route mit Authorizer fängt es ab → Route `OPTIONS /{proxy+}` ohne Authorizer anlegen.

## Aufräumen
```bash
# HTTP API
aws apigatewayv2 delete-cors-configuration --api-id $API_ID

# REST API
aws apigateway delete-method --rest-api-id $REST_ID --resource-id $RES_ID --http-method OPTIONS
aws apigateway delete-gateway-response --rest-api-id $REST_ID --response-type DEFAULT_4XX
aws apigateway delete-gateway-response --rest-api-id $REST_ID --response-type DEFAULT_5XX
aws apigateway create-deployment --rest-api-id $REST_ID --stage-name prod
rm -f cors.json mock.json header-an.json header-werte.json gw.json
```

## Mehr dazu
- [AWS: CORS für HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-cors.html)
- [AWS: CORS für REST APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-cors.html)
- [CORS auf einem S3-Bucket](../s3/cors-einrichten.md)
