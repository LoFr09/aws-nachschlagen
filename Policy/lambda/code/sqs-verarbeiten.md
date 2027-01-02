# Code: SQS verarbeiten

**Stichwörter:** python, sqs, records, body, lambda code, queue, Lambda-Code, SQS-Nachrichten, Code: Nachrichten aus Queue verarbeiten

## Wofür

Funktion liest die Nachrichten, mit denen sie aufgerufen wurde.

## Vorlage

```python
import json

def lambda_handler(event, context):
    for record in event["Records"]:
        nachricht = json.loads(record["body"])
        print(nachricht)
    return {"statusCode": 200}
```

## Darauf achten

Ohne Fehler löscht Lambda die Nachrichten selbst. Ist der Body kein JSON, `record["body"]` direkt verwenden.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
