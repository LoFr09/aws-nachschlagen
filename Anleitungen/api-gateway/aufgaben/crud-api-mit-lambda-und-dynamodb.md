[Startseite](../../../README.md) · [API Gateway](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# API zum Speichern, Lesen und Löschen (API Gateway, Lambda, DynamoDB)

**Dienst:** API Gateway · **Stichwörter:** api, crud, http api, routen, put, get, delete, items, lambda, dynamodb, serverless, routekey, internal server error

## Aufgabe

Eine Anwendung will Einträge über HTTP speichern (`PUT /items`), einzeln lesen (`GET /items/{id}`) und löschen (`DELETE /items/{id}`). Kein Server, Daten in DynamoDB.

## Lösung

1. **DynamoDB:** Tabelle `items`, Partition Key `id` (String), On-Demand.
2. **IAM:** Rolle für Lambda mit Logs und `dynamodb:PutItem`, `GetItem`, `DeleteItem` nur auf diese Tabelle. Vorlage: [Lambda und DynamoDB](../../../Policy/lambda/lambda-dynamodb.md).
3. **Lambda:** Python-Funktion mit dieser Rolle, Umgebungsvariable `TABELLE` = `items`, Code unten, **Deploy**.
4. **API Gateway > HTTP API erstellen:** Integration Lambda, die drei Routen eintragen, alle auf dieselbe Funktion. Stage `$default` mit automatischem Deploy.

```python
import json, os
import boto3

tabelle = boto3.resource("dynamodb").Table(os.environ["TABELLE"])

def antwort(code, inhalt):
    return {"statusCode": code, "headers": {"Content-Type": "application/json"},
            "body": json.dumps(inhalt, default=str)}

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

*Warum `routeKey`:* Eine Funktion bedient alle Routen und sieht daran, welche gemeint ist. Der Name im Code muss genau gleich sein wie die Route.

## Prüfen

```bash
URL=https://API-ID.execute-api.eu-central-1.amazonaws.com
curl -X PUT "$URL/items" -H "Content-Type: application/json" -d '{"id":"1","text":"Hallo"}'
curl "$URL/items/1"
curl -X DELETE "$URL/items/1"
curl -i "$URL/items/1"     # erwartet: 404
```

## Wenn es nicht geht

- `{"message":"Not Found"}` → die Route fehlt oder Methode und Pfad stimmen nicht.
- `Internal Server Error` → Fehler im Code oder in den Rechten. Logs der Funktion lesen.
- `KeyError: 'routeKey'` → REST API statt HTTP API gebaut, dort sieht das Ereignis anders aus.

## Aufräumen

API, Funktion, Log Group, Rolle, Tabelle.
