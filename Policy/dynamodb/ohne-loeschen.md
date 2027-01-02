# Ohne Löschen

**Stichwörter:** dynamodb, deletetable verbieten, deny, schutz, Darf schreiben aber Tabelle nicht löschen

## Wofür

Arbeiten mit Daten erlaubt, Tabelle löschen ausdrücklich verboten.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "dynamodb:UpdateItem",
        "dynamodb:Query"
      ],
      "Resource": "arn:aws:dynamodb:REGION:KONTO-ID:table/TABELLE"
    },
    {
      "Effect": "Deny",
      "Action": "dynamodb:DeleteTable",
      "Resource": "arn:aws:dynamodb:REGION:KONTO-ID:table/TABELLE"
    }
  ]
}
```

## Beispiel ausgefüllt

`Bestellungen` kann nicht gelöscht werden.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Tabelle `Bestellungen`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "dynamodb:UpdateItem",
        "dynamodb:Query"
      ],
      "Resource": "arn:aws:dynamodb:eu-central-1:111122223333:table/Bestellungen"
    },
    {
      "Effect": "Deny",
      "Action": "dynamodb:DeleteTable",
      "Resource": "arn:aws:dynamodb:eu-central-1:111122223333:table/Bestellungen"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
