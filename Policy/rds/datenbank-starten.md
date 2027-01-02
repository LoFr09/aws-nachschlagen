# Datenbank starten

**Stichwörter:** rds, startdbinstance, stopdbinstance, kosten sparen, Instanz, Darf Datenbank starten und stoppen

## Wofür

Eine bestimmte DB-Instanz ein- und ausschalten.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "rds:StartDBInstance",
        "rds:StopDBInstance"
      ],
      "Resource": "arn:aws:rds:REGION:KONTO-ID:db:DB-NAME"
    },
    {
      "Effect": "Allow",
      "Action": "rds:DescribeDBInstances",
      "Resource": "*"
    }
  ]
}
```

## Beispiel ausgefüllt

Nur `webshop-db`.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, DB-Instanz `webshop-db`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "rds:StartDBInstance",
        "rds:StopDBInstance"
      ],
      "Resource": "arn:aws:rds:eu-central-1:111122223333:db:webshop-db"
    },
    {
      "Effect": "Allow",
      "Action": "rds:DescribeDBInstances",
      "Resource": "*"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
