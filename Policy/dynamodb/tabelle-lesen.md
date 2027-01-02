# Tabelle lesen

**Stichwörter:** dynamodb, lesen, getitem, query, scan, read only, Darf Tabelle nur lesen

## Wofür

Lesender Zugriff auf eine Tabelle.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:BatchGetItem",
        "dynamodb:Query",
        "dynamodb:Scan",
        "dynamodb:DescribeTable"
      ],
      "Resource": "arn:aws:dynamodb:REGION:KONTO-ID:table/TABELLE"
    }
  ]
}
```

## Beispiel ausgefüllt

Nur `Bestellungen` lesen.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Tabelle `Bestellungen`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:BatchGetItem",
        "dynamodb:Query",
        "dynamodb:Scan",
        "dynamodb:DescribeTable"
      ],
      "Resource": "arn:aws:dynamodb:eu-central-1:111122223333:table/Bestellungen"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
