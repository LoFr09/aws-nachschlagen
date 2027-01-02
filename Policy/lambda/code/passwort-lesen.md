# Code: Passwort lesen

**Stichwörter:** python, boto3, secretsmanager, get_secret_value, json, lambda code, Lambda-Code, Code: Passwort lesen (Secret)

## Wofür

Funktion liest ein JSON-Secret (z. B. DB-Zugang).

## Vorlage

```python
import json
import boto3

sm = boto3.client("secretsmanager")

def lambda_handler(event, context):
    wert = sm.get_secret_value(SecretId="SECRET-NAME")["SecretString"]
    daten = json.loads(wert)
    return {"statusCode": 200, "benutzer": daten.get("username")}
```

## Darauf achten

Den Wert selbst nie ausgeben oder loggen.

## Beispiel ausgefüllt

Eingesetzt: Secret `prod/db-zugang`.

```python
import json
import boto3

sm = boto3.client("secretsmanager")

def lambda_handler(event, context):
    wert = sm.get_secret_value(SecretId="prod/db-zugang")["SecretString"]
    daten = json.loads(wert)
    return {"statusCode": 200, "benutzer": daten.get("username")}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
