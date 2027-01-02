# Code: S3 lesen

**Stichwörter:** python, boto3, get_object, s3 event, trigger, records, lambda code, Lambda-Code, S3-Trigger, Code: Datei aus S3 lesen

## Wofür

Funktion liest die Datei, deren Upload sie ausgelöst hat.

## Vorlage

```python
import boto3
from urllib.parse import unquote_plus

s3 = boto3.client("s3")

def lambda_handler(event, context):
    for record in event["Records"]:
        bucket = record["s3"]["bucket"]["name"]
        key = unquote_plus(record["s3"]["object"]["key"])
        inhalt = s3.get_object(Bucket=bucket, Key=key)["Body"].read().decode("utf-8")
        print(key, len(inhalt))
    return {"statusCode": 200}
```

## Darauf achten

Keys im Event sind URL-kodiert (Leerzeichen als `+`), deshalb `unquote_plus`. Nie in denselben Präfix zurückschreiben, der den Trigger auslöst, sonst Endlosschleife.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
