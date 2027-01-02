# S3 SNS

**Stichwörter:** sns, topic policy, s3 event, publish, benachrichtigung, S3 darf Nachrichten schicken (SNS)

## Wofür

Bucket meldet neue Objekte an ein Topic.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "s3.amazonaws.com"
      },
      "Action": "sns:Publish",
      "Resource": "arn:aws:sns:REGION:KONTO-ID:TOPIC",
      "Condition": {
        "ArnLike": {
          "aws:SourceArn": "arn:aws:s3:::BUCKET"
        },
        "StringEquals": {
          "aws:SourceAccount": "KONTO-ID"
        }
      }
    }
  ]
}
```

## Beispiel ausgefüllt

Nur `firma-reports` darf an `alarm-meldungen` senden.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Bucket `firma-reports`, SNS-Topic `alarm-meldungen`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "s3.amazonaws.com"
      },
      "Action": "sns:Publish",
      "Resource": "arn:aws:sns:eu-central-1:111122223333:alarm-meldungen",
      "Condition": {
        "ArnLike": {
          "aws:SourceArn": "arn:aws:s3:::firma-reports"
        },
        "StringEquals": {
          "aws:SourceAccount": "111122223333"
        }
      }
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
