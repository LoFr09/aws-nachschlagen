# Code: SNS senden

**Stichwörter:** python, boto3, sns, publish, lambda code, Lambda-Code, Meldung, Code: Nachricht schicken (SNS)

## Wofür

Funktion schickt eine Meldung an ein Topic.

## Vorlage

```python
import boto3

sns = boto3.client("sns")

def lambda_handler(event, context):
    sns.publish(TopicArn="arn:aws:sns:REGION:KONTO-ID:TOPIC", Subject="Meldung", Message="Alles OK")
    return {"statusCode": 200}
```

## Beispiel ausgefüllt

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, SNS-Topic `alarm-meldungen`.

```python
import boto3

sns = boto3.client("sns")

def lambda_handler(event, context):
    sns.publish(TopicArn="arn:aws:sns:eu-central-1:111122223333:alarm-meldungen", Subject="Meldung", Message="Alles OK")
    return {"statusCode": 200}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
