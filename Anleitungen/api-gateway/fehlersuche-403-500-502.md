[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Fehlersuche: API gibt 403, 500 oder 502

**Dienst:** API Gateway, Lambda · **Stichwörter:** 403 forbidden, Missing Authentication Token, 500 internal server error, 502 bad gateway, 504 endpoint request timed out, 401, 404, 429, Malformed Lambda proxy response, add-permission

## Ziel
Anhand von Statuscode und Meldung die Ursache finden.

## Voraussetzungen
```bash
REGION=eu-central-1
FUNKTION=report-schreiber
API_ID=$(aws apigatewayv2 get-apis \
  --query "Items[?Name=='bestellungen-api'].ApiId" --output text)
URL="https://$API_ID.execute-api.$REGION.amazonaws.com/bestellungen"
# REST API: ID mit aws apigateway get-rest-apis holen, URL mit /prod/bestellungen
```

## Der Reihe nach prüfen
**1. Echte Antwort ansehen**
```bash
curl -i "$URL"
```

**2. In der Tabelle nachsehen**

| Antwort | Ursache | Lösung |
|---|---|---|
| `403 Missing Authentication Token` | Pfad, Methode oder Stage falsch (REST) | URL prüfen, neu deployen |
| `403 Forbidden` | API Key fehlt, IAM-Recht fehlt, Authorizer lehnt ab, WAF blockt, Domain ohne Mapping | [API Key](api-key-und-usage-plan.md), [IAM](iam-authentifizierung.md), [Domain](eigene-domain-mit-zertifikat.md) |
| `401 Unauthorized` | Token fehlt, falsch oder abgelaufen | [JWT](jwt-authorizer-mit-cognito.md) |
| `404 Not Found` | keine passende Route (HTTP API) | Route und Stage prüfen |
| `429` | Limit erreicht | [Throttling](throttling-einstellen.md) |
| `500 Internal Server Error` | API darf Lambda nicht aufrufen, HTTP API: auch Lambda-Absturz | Schritt 3 und 4 |
| `502 Bad Gateway` | Lambda stürzt ab oder antwortet im falschen Format (REST) | Schritt 4 und 5 |
| `504` | Backend zu langsam oder nicht erreichbar | Schritt 6 |

**3. Darf API Gateway die Funktion aufrufen?**
```bash
aws lambda get-policy --function-name $FUNKTION --query Policy --output text | python3 -m json.tool
```
Nötig: `apigateway.amazonaws.com` und die richtige API-ID in `AWS:SourceArn`. Fehlt es:
```bash
aws lambda add-permission --function-name $FUNKTION \
  --statement-id apigw-$API_ID --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:$REGION:111122223333:$API_ID/*/*"
```

**4. Stürzt die Funktion ab?**
```bash
aws logs tail /aws/lambda/$FUNKTION --since 10m
```
- Traceback → Code reparieren.
- Kein Eintrag → die Funktion wurde nie aufgerufen → zurück zu 3.

**5. Stimmt das Antwortformat?** `body` muss ein Text sein:
```python
import json


def lambda_handler(event, context):
    return {"statusCode": 200, "body": json.dumps({"ok": True})}
```

**6. Zu langsam?**
```bash
aws lambda get-function-configuration --function-name $FUNKTION --query Timeout
```
HTTP API wartet höchstens 30 Sekunden, REST API standardmässig 29. Längere Arbeit über [SQS](direkt-in-sqs-schreiben.md) auslagern.

**7. Immer noch unklar?** [Access Logs einschalten](access-logs-einschalten.md) und das Feld `fehler` lesen.

**8. REST API:** nach jeder Änderung deployen.
```bash
REST_ID=$(aws apigateway get-rest-apis \
  --query "items[?name=='bestellungen-rest'].id" --output text)
aws apigateway create-deployment --rest-api-id $REST_ID --stage-name prod
```

## Prüfen, ob es geht
```bash
curl -s -o /dev/null -w '%{http_code}\n' "$URL"
```
Erwartet: `200`.

## Typische Fehler
- Test in der Lambda-Konsole geht, über die API nicht → Berechtigung aus Schritt 3 fehlt.
- `event["httpMethod"]` gibt `KeyError` → HTTP API mit Payload 2.0 → `event["routeKey"]` benutzen.
- `json.loads(None)` stürzt ab → GET hat keinen Body → `event.get("body") or "{}"`.
- Browser zeigt nur CORS → echten Code mit `curl -i` ansehen → [CORS](cors-einrichten.md).

## Aufräumen
Nur falls in Schritt 3 neu angelegt und nicht mehr nötig:
```bash
aws lambda remove-permission --function-name $FUNKTION --statement-id apigw-$API_ID
```

## Mehr dazu
- [AWS: Fehler bei HTTP API mit Lambda](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-troubleshooting-lambda.html)
- [AWS: Alle Gateway Responses mit Statuscode](https://docs.aws.amazon.com/apigateway/latest/developerguide/supported-gateway-response-types.html)
- [Policy: Lambda-Aufruf durch API Gateway](../../Policy/lambda/lambda-aufruf-durch-api-gateway.md)
