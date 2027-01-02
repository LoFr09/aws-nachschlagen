# Code: DynamoDB speichern

**Stichwörter:** python, boto3, dynamodb, put_item, lambda code, Lambda-Code, Code: Eintrag in Tabelle speichern

## Wofür

Funktion schreibt einen Eintrag in eine Tabelle.

## Vorlage

```python
import boto3

tabelle = boto3.resource("dynamodb").Table("TABELLE")

def lambda_handler(event, context):
    tabelle.put_item(Item={"id": "1", "text": "OK"})
    return {"statusCode": 200}
```

## Darauf achten

Der Schlüsselname (`id`) muss dem Partition Key der Tabelle entsprechen.

## Beispiel ausgefüllt

Eingesetzt: Tabelle `Bestellungen`.

```python
import boto3

tabelle = boto3.resource("dynamodb").Table("Bestellungen")

def lambda_handler(event, context):
    tabelle.put_item(Item={"id": "1", "text": "OK"})
    return {"statusCode": 200}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
