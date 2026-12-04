# Lambda-Code (Python): Datei in S3 ablegen

**Stichwörter:** python, boto3, put_object, lambda code, handler, s3 schreiben, sprint 2

## Wofür

Funktion legt bei jedem Aufruf eine Textdatei unter `reports/` ab.

## JSON / Code

```python
import boto3
from datetime import datetime, timezone

s3 = boto3.client("s3")
BUCKET = "BUCKET"

def lambda_handler(event, context):
    key = "reports/" + datetime.now(timezone.utc).strftime("%Y%m%d-%H%M%S") + ".txt"
    s3.put_object(Bucket=BUCKET, Key=key, Body="SPRINT-2-OK")
    return {"statusCode": 200, "key": key}
```

## Darauf achten

Runtime Python 3.x, Handler `lambda_function.lambda_handler` (Standard). Nach dem Ändern **Deploy** klicken, dann **Test**. boto3 ist in Lambda schon vorhanden.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
