# Logs lesen

**Stichwörter:** logs, lesen, getlogevents, filterlogevents, log group, fehlersuche, CloudWatch, Darf Logs lesen

## Wofür

Logs einer Funktion ansehen.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:DescribeLogStreams",
        "logs:GetLogEvents",
        "logs:FilterLogEvents"
      ],
      "Resource": "arn:aws:logs:REGION:KONTO-ID:log-group:/aws/lambda/FUNKTION:*"
    },
    {
      "Effect": "Allow",
      "Action": "logs:DescribeLogGroups",
      "Resource": "*"
    }
  ]
}
```

## Beispiel ausgefüllt

Nur die Logs von `report-schreiber`.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Funktion `report-schreiber`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:DescribeLogStreams",
        "logs:GetLogEvents",
        "logs:FilterLogEvents"
      ],
      "Resource": "arn:aws:logs:eu-central-1:111122223333:log-group:/aws/lambda/report-schreiber:*"
    },
    {
      "Effect": "Allow",
      "Action": "logs:DescribeLogGroups",
      "Resource": "*"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
