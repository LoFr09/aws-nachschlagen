[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Throttling einstellen

**Dienst:** API Gateway · **Stichwörter:** throttling, rate limit, burst, 429, Too Many Requests, drosseln, begrenzen, ThrottlingRateLimit, ThrottlingBurstLimit, stage, route, überlast

## Ziel
`GET /bestellungen` nimmt höchstens etwa 5 Anfragen pro Sekunde an, kurzzeitig 10. Der Rest bekommt `429`.

## Voraussetzungen
- HTTP API [bestellungen-api](http-api-mit-lambda.md) oder REST API [bestellungen-rest](rest-api-mit-methoden-und-stage.md) mit Stage `prod`.
- **Rate** = Anfragen pro Sekunde. **Burst** = Spitze. Die Werte sind Richtwerte, keine harte Grenze.
- Pro Kunde begrenzen: [Usage Plan](api-key-und-usage-plan.md).

## Schritte in der Konsole
**HTTP API**
1. API öffnen → links **Throttling**.
2. Stage wählen → **Edit** → bei der Route Burst `10`, Rate `5` → **Save**.

**REST API**
1. API → **Stages** → `prod` → **Stage details** → **Edit**.
2. **Throttling** an, Rate `5`, Burst `10` → **Continue** → **Save changes**. Kein Deployment nötig.

## Schritte mit der CLI
**HTTP API**, eine Route:
```bash
REGION=eu-central-1
API_ID=$(aws apigatewayv2 get-apis \
  --query "Items[?Name=='bestellungen-api'].ApiId" --output text)

cat > route.json <<'EOF'
{ "GET /bestellungen": { "ThrottlingBurstLimit": 10, "ThrottlingRateLimit": 5 } }
EOF
aws apigatewayv2 update-stage --api-id $API_ID --stage-name '$default' \
  --route-settings file://route.json
```
**REST API**, alle Methoden der Stage:
```bash
REST_ID=$(aws apigateway get-rest-apis \
  --query "items[?name=='bestellungen-rest'].id" --output text)
aws apigateway update-stage --rest-api-id $REST_ID --stage-name prod \
  --patch-operations \
    'op=replace,path=/*/*/throttling/rateLimit,value=5' \
    'op=replace,path=/*/*/throttling/burstLimit,value=10'
```
Nur eine Methode der REST API: statt `/*/*/` den Pfad `/~1bestellungen/GET/` nehmen.

## Prüfen, ob es geht
```bash
URL="https://$API_ID.execute-api.$REGION.amazonaws.com/bestellungen"
# REST API: URL="https://$REST_ID.execute-api.$REGION.amazonaws.com/prod/bestellungen"

# 200 Anfragen, 50 gleichzeitig
seq 200 | xargs -P 50 -I{} curl -s -o /dev/null -w '%{http_code}\n' "$URL" | sort | uniq -c
```
Erwartet: einige `200` und viele `429`.

## Typische Fehler
- Alle Anfragen `200` → zu langsam getestet oder gerade erst gesetzt → kurz warten, `-P` erhöhen.
- `429` ohne eigene Einstellung → Limit des Kontos erreicht, es gilt für alle APIs der Region → `aws apigateway get-account --query throttleSettings`.
- `500` statt `429` → Lambda am Limit → [Concurrency](../lambda/reserved-und-provisioned-concurrency.md).

## Aufräumen
```bash
# HTTP API
aws apigatewayv2 delete-route-settings --api-id $API_ID --stage-name '$default' \
  --route-key 'GET /bestellungen'
# REST API
aws apigateway update-stage --rest-api-id $REST_ID --stage-name prod \
  --patch-operations 'op=remove,path=/*/*'
rm -f route.json
```

## Mehr dazu
- [AWS: Throttling bei HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-throttling.html)
- [AWS: Throttling bei REST APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html)
