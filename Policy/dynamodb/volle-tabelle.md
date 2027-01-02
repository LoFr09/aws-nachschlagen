# Volle Tabelle

**Stichwörter:** dynamodb, dynamodb:*, vollzugriff, eine tabelle, Darf alles aber nur in einer Tabelle

## Wofür

Alles an einer Tabelle, an anderen nichts.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "dynamodb:*",
      "Resource": [
        "arn:aws:dynamodb:REGION:KONTO-ID:table/TABELLE",
        "arn:aws:dynamodb:REGION:KONTO-ID:table/TABELLE/*"
      ]
    }
  ]
}
```

## Darauf achten

Das zweite ARN deckt Indizes und Streams ab. Wo «least privilege» verlangt ist, lieber einzelne Aktionen.

## Beispiel ausgefüllt

Alles an `Bestellungen`, nichts an anderen Tabellen.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Tabelle `Bestellungen`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "dynamodb:*",
      "Resource": [
        "arn:aws:dynamodb:eu-central-1:111122223333:table/Bestellungen",
        "arn:aws:dynamodb:eu-central-1:111122223333:table/Bestellungen/*"
      ]
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
