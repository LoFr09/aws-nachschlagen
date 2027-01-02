# S3 speichern

**Stichwörter:** lambda, s3, putobject, reports, ausführungsrolle, Funktion darf Dateien in S3 speichern

## Wofür

Ausführungsrolle für eine Funktion, die nur nach `reports/` schreibt und loggt.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "LogGroupAnlegen",
      "Effect": "Allow",
      "Action": "logs:CreateLogGroup",
      "Resource": "arn:aws:logs:REGION:KONTO-ID:*"
    },
    {
      "Sid": "LogsSchreiben",
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:REGION:KONTO-ID:log-group:/aws/lambda/FUNKTION:*"
    },
    {
      "Sid": "NurPutObject",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::BUCKET/reports/*"
    }
  ]
}
```

## Darauf achten

Dazu [Lambda](../rollen/lambda.md). Code in [Code: S3 speichern](code/s3-speichern.md).

## Beispiel ausgefüllt

`report-schreiber` darf nur nach `firma-reports/reports/` schreiben und loggen.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Bucket `firma-reports`, Funktion `report-schreiber`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "LogGroupAnlegen",
      "Effect": "Allow",
      "Action": "logs:CreateLogGroup",
      "Resource": "arn:aws:logs:eu-central-1:111122223333:*"
    },
    {
      "Sid": "LogsSchreiben",
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:eu-central-1:111122223333:log-group:/aws/lambda/report-schreiber:*"
    },
    {
      "Sid": "NurPutObject",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::firma-reports/reports/*"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
