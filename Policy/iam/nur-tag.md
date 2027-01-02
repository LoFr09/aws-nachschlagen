# Nur Tag

**Stichwörter:** abac, tags, aws:principaltag, aws:resourcetag, team, projekt, Alle, Dienste, Zugriff nur bei passendem Tag

## Wofür

Benutzer darf nur Ressourcen bearbeiten, die dasselbe Team-Tag haben wie er selbst.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:StartInstances",
        "ec2:StopInstances"
      ],
      "Resource": "arn:aws:ec2:REGION:KONTO-ID:instance/*",
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/Team": "${aws:PrincipalTag/Team}"
        }
      }
    }
  ]
}
```

## Darauf achten

Das Tag `Team` muss am Benutzer oder an der Rolle gesetzt sein.

## Beispiel ausgefüllt

Benutzer mit `Team=web` steuert nur Instanzen mit `Team=web`.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:StartInstances",
        "ec2:StopInstances"
      ],
      "Resource": "arn:aws:ec2:eu-central-1:111122223333:instance/*",
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/Team": "${aws:PrincipalTag/Team}"
        }
      }
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
