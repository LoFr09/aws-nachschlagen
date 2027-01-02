# Code: S3 speichern

**Stichwörter:** python, boto3, put_object, lambda code, handler, s3 schreiben, Lambda-Code, Code: Datei in S3 speichern

## Wofür

Funktion legt bei jedem Aufruf eine Textdatei unter `reports/` ab.

## Vorlage

```python
import boto3
from datetime import datetime, timezone

s3 = boto3.client("s3")
ziel_bucket = "BUCKET"

def lambda_handler(event, context):
    key = "reports/" + datetime.now(timezone.utc).strftime("%Y%m%d-%H%M%S") + ".txt"
    s3.put_object(Bucket=ziel_bucket, Key=key, Body="REPORT-OK")
    return {"statusCode": 200, "key": key}
```

## Darauf achten

Handler `lambda_function.lambda_handler` (Standard). Nach dem Ändern **Deploy**, dann **Test**. boto3 ist in Lambda schon vorhanden.

## Beispiel ausgefüllt

Eingesetzt: Bucket `firma-reports`.

```python
import boto3
from datetime import datetime, timezone

s3 = boto3.client("s3")
ziel_bucket = "firma-reports"

def lambda_handler(event, context):
    key = "reports/" + datetime.now(timezone.utc).strftime("%Y%m%d-%H%M%S") + ".txt"
    s3.put_object(Bucket=ziel_bucket, Key=key, Body="REPORT-OK")
    return {"statusCode": 200, "key": key}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
