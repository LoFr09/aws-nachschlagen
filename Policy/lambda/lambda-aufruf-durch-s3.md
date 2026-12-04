# Lambda Resource Policy: S3 darf die Funktion aufrufen

**Stichwörter:** lambda, resource policy, add-permission, s3 trigger, invokefunction, aws:sourcearn, sourceaccount

## Wofür

Erlaubt einem Bucket, die Funktion bei Uploads aufzurufen.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "s3-trigger",
      "Effect": "Allow",
      "Principal": {
        "Service": "s3.amazonaws.com"
      },
      "Action": "lambda:InvokeFunction",
      "Resource": "arn:aws:lambda:REGION:KONTO-ID:function:FUNKTION",
      "Condition": {
        "ArnLike": {
          "AWS:SourceArn": "arn:aws:s3:::BUCKET"
        },
        "StringEquals": {
          "AWS:SourceAccount": "KONTO-ID"
        }
      }
    }
  ]
}
```

## Darauf achten

Wird nicht von Hand eingefügt, sondern so gesetzt (oder automatisch, wenn du den Trigger in der Lambda-Konsole anlegst):

```bash
aws lambda add-permission --function-name FUNKTION --statement-id s3-trigger \
  --action lambda:InvokeFunction --principal s3.amazonaws.com \
  --source-arn arn:aws:s3:::BUCKET --source-account KONTO-ID
```

## Beispiel ausgefüllt

Nur Bucket `firma-reports` aus Konto 111122223333 darf `report-schreiber` aufrufen.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Bucket `firma-reports`, Funktion `report-schreiber`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "s3-trigger",
      "Effect": "Allow",
      "Principal": {
        "Service": "s3.amazonaws.com"
      },
      "Action": "lambda:InvokeFunction",
      "Resource": "arn:aws:lambda:eu-central-1:111122223333:function:report-schreiber",
      "Condition": {
        "ArnLike": {
          "AWS:SourceArn": "arn:aws:s3:::firma-reports"
        },
        "StringEquals": {
          "AWS:SourceAccount": "111122223333"
        }
      }
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
