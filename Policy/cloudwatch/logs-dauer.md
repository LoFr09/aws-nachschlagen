# Logs Dauer

**Stichwörter:** logs, retention, aufbewahrung, putretentionpolicy, CloudWatch, Darf festlegen wie lange Logs bleiben

## Wofür

Aufbewahrungsdauer einer Log Group setzen.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:PutRetentionPolicy",
        "logs:DescribeLogGroups"
      ],
      "Resource": "arn:aws:logs:REGION:KONTO-ID:log-group:/aws/lambda/FUNKTION:*"
    }
  ]
}
```

## Darauf achten

CLI: `aws logs put-retention-policy --log-group-name /aws/lambda/FUNKTION --retention-in-days 7`.

## Beispiel ausgefüllt

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Funktion `report-schreiber`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:PutRetentionPolicy",
        "logs:DescribeLogGroups"
      ],
      "Resource": "arn:aws:logs:eu-central-1:111122223333:log-group:/aws/lambda/report-schreiber:*"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
