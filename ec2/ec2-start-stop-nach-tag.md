# EC2: nur getaggte Instanzen starten und stoppen

**Stichwörter:** ec2, start, stop, tag, condition, resourcetag

## Wofür

Benutzer darf nur Instanzen mit Tag `Umgebung=test` starten und stoppen.

## JSON / Code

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

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
