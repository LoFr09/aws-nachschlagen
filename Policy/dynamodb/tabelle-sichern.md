# Tabelle sichern

**Stichwörter:** dynamodb, backup, createbackup, sicherung, Darf Tabellen sichern

## Wofür

On-Demand-Backup einer Tabelle.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:CreateBackup",
        "dynamodb:DescribeBackup",
        "dynamodb:ListBackups"
      ],
      "Resource": [
        "arn:aws:dynamodb:REGION:KONTO-ID:table/TABELLE",
        "arn:aws:dynamodb:REGION:KONTO-ID:table/TABELLE/backup/*"
      ]
    }
  ]
}
```

## Beispiel ausgefüllt

Backups nur von `Bestellungen`.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Tabelle `Bestellungen`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:CreateBackup",
        "dynamodb:DescribeBackup",
        "dynamodb:ListBackups"
      ],
      "Resource": [
        "arn:aws:dynamodb:eu-central-1:111122223333:table/Bestellungen",
        "arn:aws:dynamodb:eu-central-1:111122223333:table/Bestellungen/backup/*"
      ]
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
