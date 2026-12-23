[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# REST API mit Ressource, Methoden GET/POST, Lambda-Proxy und Stage

**Dienst:** API Gateway (REST API), Lambda · **Stichwörter:** api gateway, rest api, resource, ressource, method, methode, lambda proxy, AWS_PROXY, deployment, stage, prod, invoke url, 502 bad gateway, enable cors, test-invoke-method

## Ziel
REST API `bestellungen-rest` mit der Ressource `/bestellungen` und den Methoden `GET` und `POST`, beide als Lambda-Proxy an `report-schreiber`, veröffentlicht in der Stage `prod`.

## Voraussetzungen
Funktion existiert: [Funktion mit eigener Rolle erstellen](../lambda/funktion-mit-eigener-rolle-erstellen.md). Die Funktion muss im Proxy-Format antworten (Code unten), sonst kommt `502`.

Unterschied zur HTTP API: Bei der REST API wird nichts automatisch veröffentlicht. Nach jeder Änderung braucht es ein neues **Deployment** in die Stage.

## Schritte in der Konsole
1. API Gateway → **Create API** → **REST API** → **Build**. **New API**, Name `bestellungen-rest`, Endpoint type **Regional** → **Create API**.
2. **Create resource** → Resource name `bestellungen` → **Create resource**.
3. Ressource `/bestellungen` markiert → **Create method** → Method type `GET`, Integration type **Lambda function**, **Lambda proxy integration** einschalten, Funktion `report-schreiber` → **Create method**.
4. Dasselbe für `POST`.
5. Optional CORS: Ressource markieren → **Enable CORS** → Methoden anhaken → speichern. Bei Proxy-Integration muss die Lambda den Header `Access-Control-Allow-Origin` zusätzlich selbst zurückgeben.
6. **Deploy API** → Stage **New stage**, Name `prod` → **Deploy**.
7. Die **Invoke URL** steht unter **Stages** → `prod`. Aufruf: `<Invoke URL>/bestellungen`.

## Schritte mit der CLI
```bash
REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
FUNKTION=report-schreiber

FUNKTION_ARN=$(aws lambda get-function-configuration \
  --function-name $FUNKTION --query FunctionArn --output text)

# 1. API anlegen, ID merken
API_ID=$(aws apigateway create-rest-api \
  --name bestellungen-rest \
  --endpoint-configuration types=REGIONAL \
  --query id --output text)

# 2. ID der Wurzel-Ressource "/"
ROOT_ID=$(aws apigateway get-resources --rest-api-id $API_ID \
  --query "items[?path=='/'].id" --output text)

# 3. Ressource /bestellungen
RES_ID=$(aws apigateway create-resource \
  --rest-api-id $API_ID \
  --parent-id $ROOT_ID \
  --path-part bestellungen \
  --query id --output text)

# 4. Methoden und Lambda-Proxy-Integration
#    Für Lambda ist die Integrationsmethode IMMER POST, auch bei GET.
URI="arn:aws:apigateway:$REGION:lambda:path/2015-03-31/functions/$FUNKTION_ARN/invocations"
for METHODE in GET POST; do
  aws apigateway put-method \
    --rest-api-id $API_ID --resource-id $RES_ID \
    --http-method $METHODE --authorization-type NONE
  aws apigateway put-integration \
    --rest-api-id $API_ID --resource-id $RES_ID \
    --http-method $METHODE \
    --type AWS_PROXY \
    --integration-http-method POST \
    --uri $URI
done

# 5. API Gateway darf die Funktion aufrufen (Stage/Methode/Pfad)
aws lambda add-permission \
  --function-name $FUNKTION \
  --statement-id apigw-rest-$API_ID \
  --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:$REGION:$KONTO:$API_ID/*/*/bestellungen"

# 6. Deployment in Stage prod (legt die Stage an, falls es sie nicht gibt)
aws apigateway create-deployment --rest-api-id $API_ID --stage-name prod

echo "https://$API_ID.execute-api.$REGION.amazonaws.com/prod/bestellungen"
```

Code im Proxy-Format. `body` muss ein **String** sein:
```python
import json


def lambda_handler(event, context):
    methode = event.get("httpMethod")
    headers = {
        "Content-Type": "application/json",
        "Access-Control-Allow-Origin": "*",
    }
    if methode == "GET":
        return {"statusCode": 200, "headers": headers, "body": json.dumps({"bestellungen": []})}
    if methode == "POST":
        daten = json.loads(event.get("body") or "{}")
        return {"statusCode": 201, "headers": headers, "body": json.dumps({"gespeichert": daten})}
    return {"statusCode": 405, "headers": headers, "body": json.dumps({"fehler": "Methode nicht erlaubt"})}
```

## Prüfen, ob es geht
```bash
# Test ohne Deployment, direkt in API Gateway
aws apigateway test-invoke-method --rest-api-id $API_ID --resource-id $RES_ID \
  --http-method GET --path-with-query-string '/bestellungen' --query '{Status:status,Body:body}'

URL="https://$API_ID.execute-api.eu-central-1.amazonaws.com/prod/bestellungen"
curl -i "$URL"
curl -i -X POST "$URL" -H 'content-type: application/json' -d '{"artikel": "A-100"}'
aws apigateway get-stages --rest-api-id $API_ID --query 'item[].stageName'
```
Erwartet: `200` für GET, `201` für POST, Stage `prod` in der Liste. In der Konsole gibt es dasselbe über den Tab **Test** der Methode.

## Typische Fehler
- `502 Bad Gateway` / `Malformed Lambda proxy response` → Lambda gibt nicht `statusCode` und `body` (als String) zurück, oder stürzt ab → Code anpassen, Lambda-Log lesen.
- Änderung wirkt nicht → kein neues Deployment gemacht → `create-deployment --stage-name prod` erneut.
- `{"message":"Missing Authentication Token"}` → Pfad oder Stage in der URL falsch (z. B. `/prod` vergessen) oder Methode existiert nicht.
- `500` `Internal server error` beim Aufruf über die URL → `add-permission` fehlt oder `--source-arn` passt nicht → `aws lambda get-policy --function-name report-schreiber` prüfen.
- `put-integration` mit `--integration-http-method GET` → Lambda-Aufruf scheitert → für Lambda immer `POST`.
- CORS-Fehler im Browser → bei Proxy-Integration fehlt der Header `Access-Control-Allow-Origin` in der Lambda-Antwort, oder für den Preflight fehlt die `OPTIONS`-Methode (Konsole: **Enable CORS**).

## Aufräumen
```bash
aws apigateway delete-rest-api --rest-api-id $API_ID
aws lambda remove-permission --function-name report-schreiber --statement-id apigw-rest-$API_ID
```

## Passende Policys
- [Lambda-Aufruf durch API Gateway](../../Policy/lambda/lambda-aufruf-durch-api-gateway.md)
- [Vertrauen für API Gateway](../../Policy/vertrauen/trust-api-gateway.md)
- [Python: API-Antwort](../../Policy/lambda/python-api-antwort.md)
