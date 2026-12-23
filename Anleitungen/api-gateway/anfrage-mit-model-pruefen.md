[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Anfrage mit einem Model prüfen (REST API)

**Dienst:** API Gateway (REST API) · **Stichwörter:** request validation, request validator, model, json schema, 400 bad request, Invalid request body, Missing required request parameters, pflichtfeld, eingabe prüfen

## Ziel
`POST /bestellungen` nimmt nur JSON mit `artikel` (Text) und `menge` (ganze Zahl ab 1) an. Alles andere bekommt `400`, ohne dass die Lambda läuft. Geht nur bei REST APIs.

## Voraussetzungen
REST API `bestellungen-rest` mit `POST /bestellungen` und Stage `prod`: [REST API anlegen](rest-api-mit-methoden-und-stage.md).

## Schritte in der Konsole
1. API öffnen → **Models** → **Create model**.
2. Name `Bestellung`, Content type `application/json`, Schema aus Schritt 1 der CLI einfügen → **Create**.
3. **Resources** → `/bestellungen` → `POST` → Tab **Method request** → **Edit**.
4. **Request validator**: **Validate body**.
5. **Request body** → **Add model** → Content type `application/json`, Model `Bestellung` → **Save**.
6. **Deploy API** → `prod` → **Deploy**.

## Schritte mit der CLI
```bash
API_ID=$(aws apigateway get-rest-apis \
  --query "items[?name=='bestellungen-rest'].id" --output text)
RES_ID=$(aws apigateway get-resources --rest-api-id $API_ID \
  --query "items[?path=='/bestellungen'].id" --output text)

# 1. Schema. Nur draft-04 benutzen
cat > schema.json <<'EOF'
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "title": "Bestellung",
  "type": "object",
  "required": ["artikel", "menge"],
  "properties": {
    "artikel": { "type": "string", "minLength": 1 },
    "menge": { "type": "integer", "minimum": 1 }
  }
}
EOF
aws apigateway create-model --rest-api-id $API_ID --name Bestellung \
  --content-type application/json --schema file://schema.json

# 2. Validator, der den Body prüft
VAL_ID=$(aws apigateway create-request-validator --rest-api-id $API_ID \
  --name nur-body --validate-request-body --no-validate-request-parameters \
  --query id --output text)

# 3. Beides an POST hängen (~1 steht für /)
aws apigateway update-method --rest-api-id $API_ID --resource-id $RES_ID \
  --http-method POST --patch-operations \
  op=replace,path=/requestValidatorId,value=$VAL_ID \
  op=add,path=/requestModels/application~1json,value=Bestellung

# 4. Deployen
aws apigateway create-deployment --rest-api-id $API_ID --stage-name prod
```

## Prüfen, ob es geht
```bash
URL="https://$API_ID.execute-api.eu-central-1.amazonaws.com/prod/bestellungen"

curl -i -X POST "$URL" -H 'content-type: application/json' -d '{"artikel":"A-100"}'
# erwartet: 400 {"message": "Invalid request body"}

curl -i -X POST "$URL" -H 'content-type: application/json' -d '{"artikel":"A-100","menge":2}'
# erwartet: 201 (Antwort der Lambda)
```

## Typische Fehler
- Falscher Body kommt durch → anderer `content-type` wird **nicht** geprüft → Model zusätzlich mit Content type `$default` eintragen.
- Nichts wird geprüft → Validator fehlt an der Methode oder nicht deployt.
- `400` bei richtigem Body → `"2"` ist Text, `2` ist eine Zahl.
- Welches Feld falsch ist, steht nicht in der Antwort → **Resources** → `POST` → Tab **Test** → Body eingeben → **Test** → Grund steht unten im Log.

## Aufräumen
Zuerst in der Konsole: `POST` → **Method request** → **Edit** → bei **Request validator** die Auswahl entfernen → **Save**. Dann:
```bash
aws apigateway update-method --rest-api-id $API_ID --resource-id $RES_ID \
  --http-method POST --patch-operations op=remove,path=/requestModels/application~1json
aws apigateway delete-request-validator --rest-api-id $API_ID --request-validator-id $VAL_ID
aws apigateway delete-model --rest-api-id $API_ID --model-name Bestellung
aws apigateway create-deployment --rest-api-id $API_ID --stage-name prod
rm schema.json
```

## Mehr dazu
- [AWS: Request validation](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-method-request-validation.html)
- [AWS: Schritt für Schritt](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-validation-set-up.html)
- [Fehlersuche 403, 500, 502](fehlersuche-403-500-502.md)
