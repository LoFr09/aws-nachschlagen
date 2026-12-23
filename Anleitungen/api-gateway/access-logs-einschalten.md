[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Access Logs einschalten

**Dienst:** API Gateway, CloudWatch Logs · **Stichwörter:** access log, logging, cloudwatch logs, log group, $context, integrationErrorMessage, cloudwatchRoleArn, CloudWatch Logs role ARN must be set, execution logging, wer hat aufgerufen

## Ziel
Jeder Aufruf der API steht als JSON-Zeile in CloudWatch Logs, mit Status und Fehlermeldung.

## Voraussetzungen
HTTP API [bestellungen-api](http-api-mit-lambda.md) oder REST API [bestellungen-rest](rest-api-mit-methoden-und-stage.md). Mach die Log Group und dann nur den Teil, der zu deiner API passt.

## Schritte in der Konsole
**Log Group (immer)**
1. CloudWatch → **Log groups** → **Create log group** → Name `/apigw/bestellungen` → **Create**.
2. Log Group öffnen, ARN kopieren. Ein `:*` am Ende weglassen.

**HTTP API**
1. API öffnen → **Monitor** → **Logging** → Stage `$default` → **Select** → **Edit**.
2. **Access logging** einschalten, ARN einfügen, Format **JSON** → **Save**.

**REST API**
1. API Gateway → **Settings**. Steht bei CloudWatch log role schon eine ARN: weiter mit 4.
2. IAM → **Roles** → **Create role** → **AWS service** → **API Gateway** → **Next** → **Next** → Name `apigw-logs-rolle` → **Create role**. ARN kopieren.
3. API Gateway → **Settings** → **Edit** → ARN bei CloudWatch log role eintragen → **Save changes**.
4. API öffnen → **Stages** → `prod` → **Logs and tracing** → **Edit**.
5. **Custom access logging** einschalten, ARN der Log Group, Format **JSON** → **Save changes**. Kein Deployment nötig.

## Schritte mit der CLI
**Log Group (immer)**
```bash
REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
aws logs create-log-group --log-group-name /apigw/bestellungen
aws logs put-retention-policy --log-group-name /apigw/bestellungen --retention-in-days 14
LOG_ARN=arn:aws:logs:$REGION:$KONTO:log-group:/apigw/bestellungen
```
**HTTP API**
```bash
API_ID=$(aws apigatewayv2 get-apis \
  --query "Items[?Name=='bestellungen-api'].ApiId" --output text)

# 1. Einstellungen als Datei bauen
python3 - "$LOG_ARN" <<'EOF'
import json, sys
felder = {"zeit": "$context.requestTime", "ip": "$context.identity.sourceIp",
          "route": "$context.routeKey", "status": "$context.status",
          "fehler": "$context.integrationErrorMessage",
          "authorizer": "$context.authorizer.error", "id": "$context.requestId"}
json.dump({"DestinationArn": sys.argv[1], "Format": json.dumps(felder)}, open("log.json", "w"))
EOF

# 2. Einschalten
aws apigatewayv2 update-stage --api-id $API_ID --stage-name '$default' \
  --access-log-settings file://log.json
```
**REST API**
```bash
REST_ID=$(aws apigateway get-rest-apis \
  --query "items[?name=='bestellungen-rest'].id" --output text)

# 1. Hat das Konto schon eine Log-Rolle? Kommt eine ARN: weiter mit 3
aws apigateway get-account --query cloudwatchRoleArn --output text

# 2. Rolle anlegen und eintragen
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
ROLLE_ARN=$(aws iam create-role --role-name apigw-logs-rolle \
  --assume-role-policy-document file://trust.json --query Role.Arn --output text)
aws iam attach-role-policy --role-name apigw-logs-rolle \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonAPIGatewayPushToCloudWatchLogs
sleep 10
aws apigateway update-account \
  --patch-operations op=replace,path=/cloudwatchRoleArn,value=$ROLLE_ARN

# 3. Einstellungen als Datei bauen
python3 - "$LOG_ARN" <<'EOF'
import json, sys
felder = {"zeit": "$context.requestTime", "ip": "$context.identity.sourceIp",
          "methode": "$context.httpMethod", "pfad": "$context.resourcePath",
          "status": "$context.status", "fehler": "$context.error.message",
          "id": "$context.requestId"}
json.dump([
    {"op": "replace", "path": "/accessLogSettings/destinationArn", "value": sys.argv[1]},
    {"op": "replace", "path": "/accessLogSettings/format", "value": json.dumps(felder)}],
    open("log-rest.json", "w"))
EOF

# 4. Einschalten
aws apigateway update-stage --rest-api-id $REST_ID --stage-name prod \
  --patch-operations file://log-rest.json
```

## Prüfen, ob es geht
```bash
curl -s "https://$API_ID.execute-api.$REGION.amazonaws.com/bestellungen"
# REST API: curl -s "https://$REST_ID.execute-api.$REGION.amazonaws.com/prod/bestellungen"
sleep 60
aws logs tail /apigw/bestellungen --since 10m
```
Erwartet: eine JSON-Zeile mit `"status": "200"`.

## Typische Fehler
- `CloudWatch Logs role ARN must be set in account settings` → REST API ohne Rolle im Konto → REST API, Schritt 2.
- Rolle wird abgelehnt → gerade erst angelegt oder falsche Trust Policy → warten, wiederholen.
- Keine Zeilen → falsche Stage oder falsche Log Group → `aws apigatewayv2 get-stage --api-id $API_ID --stage-name '$default'`.
- Format abgelehnt → REST API verlangt `$context.requestId` oder `$context.extendedRequestId`.

## Aufräumen
```bash
# HTTP API
aws apigatewayv2 delete-access-log-settings --api-id $API_ID --stage-name '$default'
# REST API
aws apigateway update-stage --rest-api-id $REST_ID --stage-name prod \
  --patch-operations op=remove,path=/accessLogSettings
# Immer
aws logs delete-log-group --log-group-name /apigw/bestellungen
rm -f log.json log-rest.json trust.json
```
Die Rolle gilt für **alle** REST APIs der Region. Nur löschen, wenn du sie hier angelegt hast. Zuerst API Gateway → **Settings** → **Edit** → ARN entfernen → **Save changes**, dann:
```bash
aws iam detach-role-policy --role-name apigw-logs-rolle \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonAPIGatewayPushToCloudWatchLogs
aws iam delete-role --role-name apigw-logs-rolle
```

## Mehr dazu
- [AWS: Logs für HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-logging.html)
- [AWS: Access Logs für REST APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-access-logging.html)
- [Fehlersuche 403, 500, 502](fehlersuche-403-500-502.md)
