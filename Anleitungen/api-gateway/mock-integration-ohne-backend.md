[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Mock-Integration: Antwort ohne Backend

**Dienst:** API Gateway (REST API) · **Stichwörter:** mock, mock integration, ohne lambda, feste antwort, platzhalter, health check, statusCode, mapping template, put-integration-response, integration response

## Ziel
`GET /status` antwortet mit festem JSON, ohne Lambda. Gut als Platzhalter oder Health Check. Mock gibt es nur bei REST APIs.

## Voraussetzungen
Keine. Die API `mock-api` wird hier neu angelegt.

## Schritte in der Konsole
1. API Gateway → **Create API** → **REST API** → **Build** → Name `mock-api`, **Regional** → **Create API**.
2. **Create resource** → Name `status` → **Create resource**.
3. **Create method** → `GET`, Integration type **Mock** → **Create method**.
4. Tab **Integration request** → **Edit** → **Mapping templates** → Content type `application/json`, Template body `{"statusCode": 200}` → **Save**.
5. Tab **Integration response** → bei **Default - Response** auf **Edit** → **Mapping templates** → `application/json`, Body `{"status": "ok"}` → **Save**.
6. **Deploy API** → **New stage**, Name `prod` → **Deploy**.

## Schritte mit der CLI
```bash
# 1. API und Ressource
API_ID=$(aws apigateway create-rest-api --name mock-api \
  --endpoint-configuration types=REGIONAL --query id --output text)
ROOT_ID=$(aws apigateway get-resources --rest-api-id $API_ID \
  --query "items[?path=='/'].id" --output text)
RES_ID=$(aws apigateway create-resource --rest-api-id $API_ID \
  --parent-id $ROOT_ID --path-part status --query id --output text)

# 2. Methode
aws apigateway put-method --rest-api-id $API_ID --resource-id $RES_ID \
  --http-method GET --authorization-type NONE

# 3. Mock: statusCode bestimmt, welche Antwort kommt
cat > anfrage.json <<'EOF'
{ "application/json": "{\"statusCode\": 200}" }
EOF
aws apigateway put-integration --rest-api-id $API_ID --resource-id $RES_ID \
  --http-method GET --type MOCK --request-templates file://anfrage.json

# 4. Antwort 200 erlauben und füllen
aws apigateway put-method-response --rest-api-id $API_ID --resource-id $RES_ID \
  --http-method GET --status-code 200
cat > antwort.json <<'EOF'
{ "application/json": "{\"status\": \"ok\"}" }
EOF
aws apigateway put-integration-response --rest-api-id $API_ID --resource-id $RES_ID \
  --http-method GET --status-code 200 --response-templates file://antwort.json

# 5. Deployen
aws apigateway create-deployment --rest-api-id $API_ID --stage-name prod
```

## Prüfen, ob es geht
```bash
curl -i "https://$API_ID.execute-api.eu-central-1.amazonaws.com/prod/status"
```
Erwartet: `200` und `{"status": "ok"}`.

## Typische Fehler
- `500 Internal server error` → Template der Anfrage fehlt oder hat keinen `statusCode` → Schritt 3.
- `put-integration-response` meldet einen Fehler → `put-method-response` kommt zuerst.
- `403 Missing Authentication Token` → `/prod/status` falsch geschrieben oder nicht deployt.

## Aufräumen
```bash
aws apigateway delete-rest-api --rest-api-id $API_ID
rm anfrage.json antwort.json
```

## Mehr dazu
- [AWS: Mock-Integration](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-mock-integration.html)
- [AWS: Mock in der Konsole](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-mock-integration-console.html)
- [REST API mit Lambda](rest-api-mit-methoden-und-stage.md)
