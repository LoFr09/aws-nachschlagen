[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# API Key und Usage Plan (REST API)

**Dienst:** API Gateway (REST API) · **Stichwörter:** api key, usage plan, x-api-key, quota, throttle, rate, burst, 403 forbidden, 429, Limit Exceeded, apiKeyRequired, kontingent, kunde

## Ziel
`GET /bestellungen` geht nur noch mit Header `x-api-key`. Pro Schlüssel sind 5 Anfragen pro Sekunde und 1000 pro Monat erlaubt.

## Voraussetzungen
- REST API `bestellungen-rest` mit Stage `prod`: [REST API anlegen](rest-api-mit-methoden-und-stage.md). HTTP APIs haben keine Usage Plans.
- Ein API Key ist **kein** Login. Für echten Zugriffsschutz: [IAM](iam-authentifizierung.md), [JWT](jwt-authorizer-mit-cognito.md) oder [Lambda Authorizer](lambda-authorizer-http-api.md).

## Schritte in der Konsole
1. API öffnen → **Resources** → Methode `GET` → **Method request** → **Edit**.
2. **API key required** ankreuzen → **Save**.
3. **Deploy API** → Stage `prod` → **Deploy**.
4. Links **API keys** → **Create API key** → Name `kunde-a`, **Auto generate** → **Save**.
5. Links **Usage plans** → **Create usage plan** → Name `standard`, Rate `5`, Burst `10`, Quota `1000` pro Monat → **Create usage plan**.
6. Usage Plan öffnen → **Associated stages** → **Add stage** → API und `prod` → **Add to usage plan**.
7. **Associated API keys** → **Add API key** → **Add existing key** → `kunde-a` → **Add API key**.

## Schritte mit der CLI
```bash
API_ID=$(aws apigateway get-rest-apis \
  --query "items[?name=='bestellungen-rest'].id" --output text)
RES_ID=$(aws apigateway get-resources --rest-api-id $API_ID \
  --query "items[?path=='/bestellungen'].id" --output text)

# 1. Methode verlangt einen Key, dann neu deployen
aws apigateway update-method --rest-api-id $API_ID --resource-id $RES_ID \
  --http-method GET --patch-operations op=replace,path=/apiKeyRequired,value=true
aws apigateway create-deployment --rest-api-id $API_ID --stage-name prod

# 2. Key anlegen
KEY_ID=$(aws apigateway create-api-key --name kunde-a --enabled \
  --query id --output text)

# 3. Usage Plan mit Stage, Rate und Quota
PLAN_ID=$(aws apigateway create-usage-plan --name standard \
  --throttle burstLimit=10,rateLimit=5 \
  --quota limit=1000,offset=0,period=MONTH \
  --api-stages apiId=$API_ID,stage=prod \
  --query id --output text)

# 4. Key in den Plan
aws apigateway create-usage-plan-key --usage-plan-id $PLAN_ID \
  --key-id $KEY_ID --key-type API_KEY
```

## Prüfen, ob es geht
```bash
URL="https://$API_ID.execute-api.eu-central-1.amazonaws.com/prod/bestellungen"

curl -s -o /dev/null -w '%{http_code}\n' "$URL"
# erwartet: 403

KEY=$(aws apigateway get-api-key --api-key $KEY_ID --include-value --query value --output text)
curl -s -o /dev/null -w '%{http_code}\n' -H "x-api-key: $KEY" "$URL"
# erwartet: 200
```

## Typische Fehler
- `403 {"message":"Forbidden"}` trotz Key → Key nicht im Usage Plan oder Stage fehlt im Plan → Schritt 3 und 4 prüfen.
- Geht auch ohne Key → nach dem Ändern nicht deployt → `create-deployment`.
- Neuer Key geht noch nicht → die Zuordnung braucht ein paar Minuten.
- `429` → Rate oder Quota erreicht → `aws apigateway get-usage-plan --usage-plan-id $PLAN_ID`.
- Browser meldet CORS → `x-api-key` fehlt bei `Access-Control-Allow-Headers` → [CORS](cors-einrichten.md).

## Aufräumen
```bash
aws apigateway delete-usage-plan-key --usage-plan-id $PLAN_ID --key-id $KEY_ID
aws apigateway delete-api-key --api-key $KEY_ID
aws apigateway update-usage-plan --usage-plan-id $PLAN_ID \
  --patch-operations op=remove,path=/apiStages,value=$API_ID:prod
aws apigateway delete-usage-plan --usage-plan-id $PLAN_ID
aws apigateway update-method --rest-api-id $API_ID --resource-id $RES_ID \
  --http-method GET --patch-operations op=replace,path=/apiKeyRequired,value=false
aws apigateway create-deployment --rest-api-id $API_ID --stage-name prod
```

## Mehr dazu
- [AWS: Usage Plans und API Keys](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-api-usage-plans.html)
- [AWS: Usage Plan einrichten](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-create-usage-plans.html)
- [Throttling einstellen](throttling-einstellen.md)
