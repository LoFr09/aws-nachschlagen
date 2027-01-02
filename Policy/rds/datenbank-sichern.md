# Datenbank sichern

**Stichwörter:** rds, snapshot, backup, createdbsnapshot, Darf Datenbank sichern

## Wofür

Snapshots einer bestimmten Instanz anlegen.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "rds:CreateDBSnapshot",
      "Resource": [
        "arn:aws:rds:REGION:KONTO-ID:db:DB-NAME",
        "arn:aws:rds:REGION:KONTO-ID:snapshot:*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "rds:DescribeDBInstances",
        "rds:DescribeDBSnapshots"
      ],
      "Resource": "*"
    }
  ]
}
```

## Darauf achten

Beide ARNs nötig: die Instanz und der entstehende Snapshot.

## Beispiel ausgefüllt

Nur Snapshots von `webshop-db`.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, DB-Instanz `webshop-db`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "rds:CreateDBSnapshot",
      "Resource": [
        "arn:aws:rds:eu-central-1:111122223333:db:webshop-db",
        "arn:aws:rds:eu-central-1:111122223333:snapshot:*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "rds:DescribeDBInstances",
        "rds:DescribeDBSnapshots"
      ],
      "Resource": "*"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
