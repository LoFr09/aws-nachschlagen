[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# HTTP API mit Lambda-Integration, Routen GET/POST und CORS

**Dienst:** API Gateway (HTTP API), Lambda · **Stichwörter:** api gateway, http api, apigatewayv2, lambda integration, route, GET, POST, cors, $default stage, auto deploy, invoke url, payload format 2.0, routeKey, 403, 500

## Ziel
Eine HTTP API `bestellungen-api` mit den Routen `GET /bestellungen` und `POST /bestellungen`, beide an `report-schreiber`. CORS erlaubt Aufrufe aus dem Browser.

## Voraussetzungen
Funktion existiert: [Funktion mit eigener Rolle erstellen](../lambda/funktion-mit-eigener-rolle-erstellen.md). Kette ist immer API Gateway → Lambda → Datenbank. API Gateway selbst schreibt nirgends hin.

## Schritte in der Konsole
1. API Gateway → **Create API** → bei **HTTP API** auf **Build**.
2. **Add integration** → **Lambda** → `report-schreiber`. API name `bestellungen-api` → Next.
3. Routen: Methode `GET`, Pfad `/bestellungen`, Ziel `report-schreiber`. Zweite Route `POST` `/bestellungen`, gleiches Ziel → Next.
4. Stage `$default` mit **Auto-deploy** lassen → Next → **Create**.
5. CORS: links **CORS** → **Configure** → Access-Control-Allow-Origin `*` (oder die genaue Website), Allow-Methods `GET`, `POST`, Allow-Headers `content-type` → **Save**.
6. Die **Invoke URL** steht auf der Übersichtsseite der API. Die Konsole setzt die Berechtigung auf der Funktion selbst.

## Schritte mit der CLI
```bash
REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
FUNKTION=report-schreiber

FUNKTION_ARN=$(aws lambda get-function-configuration \
  --function-name $FUNKTION --query FunctionArn --output text)

# 1. API mit CORS anlegen
API_ID=$(aws apigatewayv2 create-api \
  --name bestellungen-api \
  --protocol-type HTTP \
  --cors-configuration 'AllowOrigins=*,AllowMethods=GET,POST,AllowHeaders=content-type' \
  --query ApiId --output text)

# 2. Lambda-Integration (bei der CLI ist die Payload-Version Pflicht)
INT_ID=$(aws apigatewayv2 create-integration \
  --api-id $API_ID \
  --integration-type AWS_PROXY \
  --integration-uri $FUNKTION_ARN \
  --payload-format-version 2.0 \
  --query IntegrationId --output text)

# 3. Routen. Route Key = "<METHODE> <PFAD>", Ziel = integrations/<ID>
aws apigatewayv2 create-route --api-id $API_ID \
  --route-key "GET /bestellungen" --target integrations/$INT_ID
aws apigatewayv2 create-route --api-id $API_ID \
  --route-key "POST /bestellungen" --target integrations/$INT_ID

# 4. Stage $default mit Auto-Deploy (einfache Anführungszeichen wegen $)
aws apigatewayv2 create-stage --api-id $API_ID \
  --stage-name '$default' --auto-deploy

# 5. API Gateway darf die Funktion aufrufen (alle Stages, alle Routen dieser API)
aws lambda add-permission \
  --function-name $FUNKTION \
  --statement-id apigw-$API_ID \
  --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:$REGION:$KONTO:$API_ID/*/*"

echo "https://$API_ID.execute-api.$REGION.amazonaws.com/bestellungen"
```

Schnellvariante ohne eigene Routen: `aws apigatewayv2 create-api --name bestellungen-api --protocol-type HTTP --target $FUNKTION_ARN` legt Integration, eine Catch-all-Route und die Stage `$default` mit Auto-Deploy an. Die Berechtigung (Schritt 5) brauchst du trotzdem.

CORS nachträglich ändern:
```bash
aws apigatewayv2 update-api --api-id $API_ID \
  --cors-configuration 'AllowOrigins=https://www.example.com,AllowMethods=GET,POST'
```

Code, der nach Route unterscheidet (Payload 2.0):
```python
import json


def antwort(status, daten):
    return {
        "statusCode": status,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps(daten),
    }


def lambda_handler(event, context):
    route = event.get("routeKey")
    if route == "GET /bestellungen":
        return antwort(200, {"bestellungen": []})
    if route == "POST /bestellungen":
        daten = json.loads(event.get("body") or "{}")
        return antwort(201, {"gespeichert": daten})
    return antwort(404, {"fehler": "unbekannte Route"})
```

## Prüfen, ob es geht
```bash
URL="https://$API_ID.execute-api.eu-central-1.amazonaws.com/bestellungen"
curl -i "$URL"
curl -i -X POST "$URL" -H 'content-type: application/json' -d '{"artikel": "A-100"}'
# CORS-Preflight
curl -i -X OPTIONS "$URL" -H 'Origin: https://www.example.com' -H 'Access-Control-Request-Method: POST'
aws apigatewayv2 get-routes --api-id $API_ID --query 'Items[].RouteKey'
```
Erwartet: `200` für GET, `201` für POST, beim OPTIONS-Aufruf Header `access-control-allow-origin`.

## Typische Fehler
- `{"message":"Internal Server Error"}` (500) → API Gateway darf die Funktion nicht aufrufen (Schritt 5 fehlt oder falscher `--source-arn`) oder die Funktion stürzt ab → `aws lambda get-policy` und Lambda-Log prüfen.
- `{"message":"Not Found"}` (404) → Pfad oder Methode passt zu keiner Route, oder die Stage fehlt bzw. ist nicht deployed → bei eigener Stage ohne Auto-Deploy muss ein Deployment gemacht werden.
- CORS-Fehler im Browser, obwohl die Lambda CORS-Header zurückgibt → ist CORS auf der API konfiguriert, ignoriert API Gateway die CORS-Header der Lambda → CORS auf der API setzen, nicht im Code.
- CORS-Header kommen nicht → Anfrage ohne `Origin`-Header. Ohne `Origin` schickt API Gateway keine CORS-Header.
- `$default` wird zu leerem Text → in doppelten Anführungszeichen ersetzt die Shell `$default` → einfache Anführungszeichen.

## Aufräumen
```bash
aws apigatewayv2 delete-api --api-id $API_ID
aws lambda remove-permission --function-name report-schreiber --statement-id apigw-$API_ID
```
Löscht die API mit allen Routen, Integrationen und Stages.

## Passende Policys
- [Lambda-Aufruf durch API Gateway](../../Policy/lambda/lambda-aufruf-durch-api-gateway.md)
- [Python: API-Antwort](../../Policy/lambda/python-api-antwort.md)
- [Python: DynamoDB schreiben](../../Policy/lambda/python-dynamodb-put.md)
- [Python: DynamoDB lesen](../../Policy/lambda/python-dynamodb-get.md)
