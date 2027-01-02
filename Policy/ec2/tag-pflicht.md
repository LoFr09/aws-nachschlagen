# Tag Pflicht

**Stichwörter:** ec2, start, stop, tag, condition, resourcetag, abac, Instanzen, Darf nur Server mit bestimmtem Tag starten

## Wofür

Benutzer darf nur Instanzen mit Tag `Umgebung=test` starten und stoppen.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Anzeigen",
      "Effect": "Allow",
      "Action": "ec2:DescribeInstances",
      "Resource": "*"
    },
    {
      "Sid": "StartStop",
      "Effect": "Allow",
      "Action": [
        "ec2:StartInstances",
        "ec2:StopInstances"
      ],
      "Resource": "arn:aws:ec2:REGION:KONTO-ID:instance/*",
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/Umgebung": "test"
        }
      }
    }
  ]
}
```

## Darauf achten

`Describe…`-Aktionen kennen keine Ressourcen-Einschränkung, deshalb `*`.

## Beispiel ausgefüllt

Instanzen mit `Umgebung=test` gehen, Instanzen mit `Umgebung=prod` nicht.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Anzeigen",
      "Effect": "Allow",
      "Action": "ec2:DescribeInstances",
      "Resource": "*"
    },
    {
      "Sid": "StartStop",
      "Effect": "Allow",
      "Action": [
        "ec2:StartInstances",
        "ec2:StopInstances"
      ],
      "Resource": "arn:aws:ec2:eu-central-1:111122223333:instance/*",
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/Umgebung": "test"
        }
      }
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
