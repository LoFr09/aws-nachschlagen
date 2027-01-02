# Code: DynamoDB lesen

**Stichwörter:** python, boto3, dynamodb, get_item, lambda code, lesen, Lambda-Code, Code: Eintrag aus Tabelle lesen

## Wofür

Funktion liest einen Eintrag über den Schlüssel.

## Vorlage

```python
import boto3

tabelle = boto3.resource("dynamodb").Table("TABELLE")

def lambda_handler(event, context):
    antwort = tabelle.get_item(Key={"id": "1"})
    item = antwort.get("Item")
    return {"statusCode": 200 if item else 404, "item": item}
```

## Darauf achten

Fehlt der Eintrag, gibt es kein `Item` im Ergebnis, keinen Fehler.

## Beispiel ausgefüllt

Eingesetzt: Tabelle `Bestellungen`.

```python
import boto3

tabelle = boto3.resource("dynamodb").Table("Bestellungen")

def lambda_handler(event, context):
    antwort = tabelle.get_item(Key={"id": "1"})
    item = antwort.get("Item")
    return {"statusCode": 200 if item else 404, "item": item}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
