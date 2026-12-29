[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlersuche: API gibt 403, 500 oder 502

**Dienst:** API Gateway, Lambda · **Stichwörter:** 403 forbidden, Missing Authentication Token, 500 internal server error, 502 bad gateway, 504 endpoint request timed out, 401, 404, 429, Malformed Lambda proxy response, add-permission

## Ziel
Die API gibt einen Fehler. Nummer und Text zeigen dir, wo du suchen musst.

## Der Reihe nach prüfen
1. Echte Antwort ansehen, in CloudShell mit deiner Adresse:
```bash
curl -i https://abc123.execute-api.eu-central-1.amazonaws.com/bestellungen
```
2. In der Tabelle suchen:

| Antwort | Nachsehen und beheben |
|---|---|
| `403 Missing Authentication Token` | Pfad, Methode oder Stage falsch, oder nicht deployt (REST) |
| `403 Forbidden` | [API Key](api-key-und-usage-plan.md), [IAM](iam-authentifizierung.md), Authorizer, WAF oder [Domain](eigene-domain-mit-zertifikat.md) |
| `401` | [Token](jwt-authorizer-mit-cognito.md) fehlt oder ist abgelaufen |
| `404` | keine passende Route |
| `429` | [Limit](throttling-einstellen.md) erreicht |
| `500` | Schritt 3, dann 4 |
| `502` | Schritt 4 |
| `504` | Schritt 5 |

3. **Darf die API die Lambda aufrufen?** Lambda → **Configuration** → **Permissions** → **Resource-based policy statements**. Dort muss deine API stehen. Fehlt sie: **Edit** → [diesen Eintrag](../../Policy/lambda/lambda-aufruf-durch-api-gateway.md) ergänzen, die anderen stehen lassen → **Save**.
4. **Stürzt der Code ab?** Lambda → **Monitor** → **View CloudWatch logs**. `body` muss Text sein:
```python
import json

def lambda_handler(event, context):
    return {"statusCode": 200, "body": json.dumps({"ok": True})}
```
5. **Zu langsam?** HTTP API wartet höchstens 30 Sekunden, REST normal 29. Langes über [SQS](direkt-in-sqs-schreiben.md) auslagern.
6. REST API: **Deploy API**.
7. Immer noch unklar? [Access Logs](access-logs-einschalten.md).

## Prüfen
Befehl aus Schritt 1 nochmals: `200`.

## Typische Fehler
- Test in Lambda geht, über die API nicht → Schritt 3.
- `KeyError: 'httpMethod'` → bei HTTP API `event["routeKey"]` nehmen.
- `json.loads(None)` → GET hat keinen Inhalt: `event.get("body") or "{}"`.

## Aufräumen
Access Logs wieder ausschalten, sie kosten.

## Mehr dazu
[API Gateway einfach erklärt](einfach-erklaert.md) · [Policy: Aufruf](../../Policy/lambda/lambda-aufruf-durch-api-gateway.md) · [AWS: Fehler mit Lambda](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-troubleshooting-lambda.html) · [AWS: Alle Antworten](https://docs.aws.amazon.com/apigateway/latest/developerguide/supported-gateway-response-types.html)
