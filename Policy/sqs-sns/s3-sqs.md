# S3 SQS

**Stichwörter:** sqs, queue policy, s3 event notification, sendmessage, aws:sourcearn, Nachrichten, S3 darf in die Queue schreiben

## Wofür

Bucket meldet neue Objekte an eine Queue.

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
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:REGION:KONTO-ID:QUEUE",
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

## Darauf achten

Ohne diese Policy lehnt S3 das Speichern der Event Notification ab.

## Beispiel ausgefüllt

Nur `firma-reports` darf an `bestell-queue` senden.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Bucket `firma-reports`, SQS-Queue `bestell-queue`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "s3.amazonaws.com"
      },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:eu-central-1:111122223333:bestell-queue",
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
