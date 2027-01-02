# Eigene Einträge

**Stichwörter:** dynamodb, leadingkeys, fine-grained, eigene einträge, partition key, abac, Jeder sieht nur seine eigenen Einträge (LeadingKeys)

## Wofür

Jeder Benutzer darf nur Einträge lesen und schreiben, deren Partition Key sein Name ist.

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
      "Resource": "arn:aws:dynamodb:REGION:KONTO-ID:table/TABELLE",
      "Condition": {
        "ForAllValues:StringEquals": {
          "dynamodb:LeadingKeys": [
            "${aws:username}"
          ]
        }
      }
    }
  ]
}
```

## Darauf achten

Der Partition Key der Tabelle muss den Benutzernamen enthalten.

## Beispiel ausgefüllt

`anna` sieht in `Bestellungen` nur Einträge mit Partition Key `anna`.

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
      "Resource": "arn:aws:dynamodb:eu-central-1:111122223333:table/Bestellungen",
      "Condition": {
        "ForAllValues:StringEquals": {
          "dynamodb:LeadingKeys": [
            "${aws:username}"
          ]
        }
      }
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
