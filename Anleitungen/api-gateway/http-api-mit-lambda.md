[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# HTTP API mit Lambda-Integration, Routen GET/POST und CORS

**Dienst:** API Gateway (HTTP API), Lambda · **Stichwörter:** api gateway, http api, apigatewayv2, lambda integration, route, GET, POST, cors, $default stage, auto deploy, invoke url, payload format 2.0, routeKey, 403, 500

## Ziel
Eine Webadresse, die deine Lambda (Code ohne Server) startet. HTTP API ist die einfache, günstige Art.

## Voraussetzungen
[Lambda `report-schreiber`](../lambda/funktion-mit-eigener-rolle-erstellen.md) mit Python.

## Schritte in der Konsole
1. Lambda → `report-schreiber` → Code einfügen → **Deploy**:
```python
import json

def antwort(status, daten):
    return {"statusCode": status, "body": json.dumps(daten)}

def lambda_handler(event, context):
    route = event.get("routeKey")
    if route == "GET /bestellungen":
        return antwort(200, {"bestellungen": []})
    if route == "POST /bestellungen":
        return antwort(201, {"gespeichert": json.loads(event.get("body") or "{}")})
    return antwort(404, {"fehler": "unbekannte Route"})
```
2. API Gateway → **Create API** → **HTTP API** → **Build**.
3. Name `bestellungen-api`, **Add integration** → **Lambda** → `report-schreiber` → **Next**.
4. Route `GET` `/bestellungen` und Route `POST` `/bestellungen`, beide zur Lambda → **Next**.
5. Stage `$default` mit **Auto-deploy** lassen → **Next** → **Create**.
6. **Invoke URL** kopieren.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| ein Eintrag, z. B. `/bestellungen/5` | Route `/bestellungen/{id}`, im Code `event["pathParameters"]["id"]` |
| `?status=offen` | im Code `event["queryStringParameters"]["status"]` |
| alle Pfade | Route `ANY /{proxy+}` |
| Webseite im Browser ruft auf | [CORS](cors-einrichten.md) |
| Daten speichern | [API mit DynamoDB](aufgaben/crud-api-mit-lambda-und-dynamodb.md) |

## Prüfen
1. Invoke URL plus `/bestellungen` im Browser: `{"bestellungen": []}`.
2. POST in CloudShell, mit deiner Adresse:
```bash
curl -i -X POST https://abc123.execute-api.eu-central-1.amazonaws.com/bestellungen -H 'content-type: application/json' -d '{"artikel":"A-100"}'
```
Es kommt `201`.

## Typische Fehler
- `Internal Server Error` → Code stürzt ab, oder das Recht zum Aufrufen fehlt. [Fehlersuche](fehlersuche-403-500-502.md).
- `Not Found` → `/bestellungen` fehlt, oder die Route heisst anders.
- «unbekannte Route» → Text im Code muss genau der Route entsprechen.

## Aufräumen
API löschen, dann Lambda und Rolle. Kosten entstehen nur pro Aufruf.

## Mehr dazu
[API Gateway einfach erklärt](einfach-erklaert.md) · [Policy: Aufruf durch API Gateway](../../Policy/lambda/lambda-aufruf-durch-api-gateway.md) · [AWS: HTTP API erstellen](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop.html)
