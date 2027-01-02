# Code: API Antwort

**Stichwörter:** python, api gateway, function url, http, json antwort, statuscode, headers, Lambda-Code, Code: Antwort an eine API geben

## Wofür

Funktion antwortet einer HTTP-Anfrage mit JSON.

## Vorlage

```python
import json

def lambda_handler(event, context):
    return {
        "statusCode": 200,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps({"status": "OK"}),
    }
```

## Darauf achten

`body` muss ein String sein, deshalb `json.dumps`.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
