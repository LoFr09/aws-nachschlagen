[Startseite](../../../README.md) · [API Gateway](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# API zum Speichern, Lesen und Löschen (API Gateway, Lambda, DynamoDB)

**Dienst:** API Gateway · **Stichwörter:** api, crud, http api, routen, put, get, delete, items, lambda, dynamodb, serverless, routekey, internal server error

## Aufgabe
Eine App will Einträge über das Internet speichern (`PUT /items`), einzeln lesen (`GET /items/{id}`) und löschen (`DELETE /items/{id}`). Ohne Server, Daten in DynamoDB.

## Lösung
<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

1. DynamoDB → **Create table** → Name `items`, Partition key `id` (String) → **Create table**.
2. [Lambda anlegen](../../lambda/funktion-mit-eigener-rolle-erstellen.md), Python, Name `items-api`.
3. **Configuration** → **Permissions** → Rolle anklicken → **Add permissions** → **Create inline policy** → **JSON**. Erlauben: `dynamodb:PutItem`, `GetItem` und `DeleteItem` auf `items`. Vorlage: [Lambda und DynamoDB](../../../Policy/lambda/lambda-dynamodb.md).
4. **Configuration** → **Environment variables** → `TABELLE` = `items`.
5. Code einfügen → **Deploy**:

```python
import json, os
import boto3

tabelle = boto3.resource("dynamodb").Table(os.environ["TABELLE"])

def antwort(code, inhalt):
    return {"statusCode": code, "body": json.dumps(inhalt, default=str)}

def lambda_handler(event, context):
    route = event["routeKey"]
    if route == "PUT /items":
        daten = json.loads(event["body"])
        tabelle.put_item(Item={"id": str(daten["id"]), "text": str(daten["text"])})
        return antwort(200, {"gespeichert": daten["id"]})
    schluessel = {"id": event["pathParameters"]["id"]}
    if route == "GET /items/{id}":
        item = tabelle.get_item(Key=schluessel).get("Item")
        return antwort(200, item) if item else antwort(404, {"fehler": "nicht gefunden"})
    if route == "DELETE /items/{id}":
        tabelle.delete_item(Key=schluessel)
        return antwort(200, {"geloescht": schluessel["id"]})
    return antwort(400, {"fehler": route})
```

6. API Gateway → **Create API** → **HTTP API** → **Build** → Integration **Lambda** `items-api`.
7. Die drei Routen eintragen, alle zu `items-api`. Stage `$default` mit **Auto-deploy** → **Create**.

`routeKey` sagt dem Code, welche Route gemeint ist. Der Text muss genau gleich sein.

</details>

## Prüfen
In CloudShell, mit deiner Adresse:
```bash
URL=https://abc123.execute-api.eu-central-1.amazonaws.com
curl -X PUT $URL/items -H 'content-type: application/json' -d '{"id":"1","text":"Hallo"}'
curl $URL/items/1
curl -X DELETE $URL/items/1
curl -i $URL/items/1     # 404
```

## Wenn es nicht geht
- `{"message":"Not Found"}` → Route fehlt oder ist anders geschrieben.
- `Internal Server Error` → Log der Lambda lesen. Oft fehlt das Recht auf die Tabelle.
- `KeyError: 'routeKey'` → du hast eine REST API gebaut, es braucht eine HTTP API.

## Aufräumen
API, Lambda, Log Group, Rolle, Tabelle.

## Mehr dazu
[API Gateway einfach erklärt](../einfach-erklaert.md) · [HTTP API mit Lambda](../http-api-mit-lambda.md) · [AWS: Gleiche Aufgabe als Tutorial](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-dynamo-db.html)
