# X-Ray

**Stichwörter:** lambda, x-ray, tracing, puttracesegments, AWSXRayDaemonWriteAccess, Funktion darf Laufzeiten aufzeichnen (X-Ray)

## Wofür

Funktion schickt Traces an X-Ray.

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
      "Effect": "Allow",
      "Action": [
        "xray:PutTraceSegments",
        "xray:PutTelemetryRecords"
      ],
      "Resource": "*"
    }
  ]
}
```

## Darauf achten

Tracing zusätzlich in der Funktion einschalten (Configuration → Monitoring).

## Beispiel ausgefüllt

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Funktion `report-schreiber`.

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
      "Effect": "Allow",
      "Action": [
        "xray:PutTraceSegments",
        "xray:PutTelemetryRecords"
      ],
      "Resource": "*"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
