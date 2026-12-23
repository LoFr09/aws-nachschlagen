[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Stage-Variablen und Canary Release (REST API)

**Dienst:** API Gateway (REST API) · **Stichwörter:** stage variable, stageVariables, canary, canary release, percentTraffic, stageVariableOverrides, promote canary, schrittweise ausrollen, neue version testen, lambda alias

## Ziel
Eine REST API liest die Stage-Variable `version`. 20 % der Anfragen bekommen die neue Version, danach übernimmst du sie für alle. Canary gibt es nur bei REST APIs.

## Voraussetzungen
Keine. Die Test-API `canary-api` antwortet ohne Lambda, damit man den Effekt direkt sieht.

## Schritte in der Konsole
Zuerst Schritt 1 und 2 der CLI, damit es die API und die Stage `prod` gibt.
1. `canary-api` öffnen → **Stages** → `prod` → Tab **Stage variables**: `version` = `v1` steht da.
2. Tab **Canary** → **Create canary**.
3. **Canary** auf `20` Prozent, bei **Canary override** `version` = `v2` → unten bestätigen.
4. Testen (siehe unten).
5. Tab **Canary** → **Promote canary** → nochmals **Promote canary**.
6. Danach im Tab **Canary** den Canary löschen, sonst bleibt er aktiv.

Änderst du bei aktivem Canary die API: **Deploy API** → `prod` → **Deploy** geht nur in den Canary.

## Schritte mit der CLI
```bash
# 1. API mit Mock-Antwort, die die Stage-Variable zeigt
API_ID=$(aws apigateway create-rest-api --name canary-api \
  --endpoint-configuration types=REGIONAL --query id --output text)
ROOT_ID=$(aws apigateway get-resources --rest-api-id $API_ID \
  --query "items[?path=='/'].id" --output text)
aws apigateway put-method --rest-api-id $API_ID --resource-id $ROOT_ID \
  --http-method GET --authorization-type NONE
cat > anfrage.json <<'EOF'
{ "application/json": "{\"statusCode\": 200}" }
EOF
cat > antwort.json <<'EOF'
{ "application/json": "{\"version\": \"$stageVariables.version\"}" }
EOF
aws apigateway put-integration --rest-api-id $API_ID --resource-id $ROOT_ID \
  --http-method GET --type MOCK --request-templates file://anfrage.json
aws apigateway put-method-response --rest-api-id $API_ID --resource-id $ROOT_ID \
  --http-method GET --status-code 200
aws apigateway put-integration-response --rest-api-id $API_ID --resource-id $ROOT_ID \
  --http-method GET --status-code 200 --response-templates file://antwort.json

# 2. Stage prod mit version=v1. Ein Canary geht nur auf einer bestehenden Stage
aws apigateway create-deployment --rest-api-id $API_ID --stage-name prod \
  --variables version=v1

# 3. Canary: 20 % bekommen version=v2
cat > canary.json <<'EOF'
{ "percentTraffic": 20, "stageVariableOverrides": { "version": "v2" }, "useStageCache": false }
EOF
aws apigateway create-deployment --rest-api-id $API_ID --stage-name prod \
  --canary-settings file://canary.json
```
Nach dem Test **übernehmen**:
```bash
aws apigateway update-stage --rest-api-id $API_ID --stage-name prod --patch-operations \
  op=copy,from=/canarySettings/deploymentId,path=/deploymentId \
  op=replace,path=/variables/version,value=v2
aws apigateway update-stage --rest-api-id $API_ID --stage-name prod \
  --patch-operations op=remove,path=/canarySettings
```
Oder **abbrechen**: nur den zweiten Befehl ausführen. Dann bleibt alles bei `v1`.

Mit Lambda: in der Integration statt des Namens `funktion:${stageVariables.alias}` eintragen und für **jeden** Alias `aws lambda add-permission` mit `--qualifier` setzen.

## Prüfen, ob es geht
```bash
URL="https://$API_ID.execute-api.eu-central-1.amazonaws.com/prod"
for i in $(seq 50); do curl -s "$URL"; echo; done | sort | uniq -c
```
Erwartet mit Canary: etwa 40-mal `v1`, etwa 10-mal `v2`. Nach dem Übernehmen nur noch `v2`.

## Typische Fehler
- Neues Deployment ist nicht für alle sichtbar → Canary ist noch aktiv → übernehmen oder entfernen.
- Canary lässt sich nicht anlegen → Stage existiert noch nicht → Schritt 2 zuerst.
- `version` ist leer → Variable auf der Stage nicht gesetzt oder `$` von der Shell ersetzt → `<<'EOF'`.
- `500` mit Lambda-Alias → Berechtigung auf dem Alias fehlt → `add-permission --qualifier`.

## Aufräumen
```bash
aws apigateway delete-rest-api --rest-api-id $API_ID
rm anfrage.json antwort.json canary.json
```

## Mehr dazu
- [AWS: Canary Release](https://docs.aws.amazon.com/apigateway/latest/developerguide/canary-release.html)
- [AWS: Stage-Variablen](https://docs.aws.amazon.com/apigateway/latest/developerguide/stage-variables.html)
- [Lambda: Versionen und Alias](../lambda/versionen-und-alias.md)
