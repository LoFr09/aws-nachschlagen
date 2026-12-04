# IAM: eigenen Benutzer ansehen

**Stichwörter:** iam, getuser, eigener user, aws:username, variable

## Wofür

Jeder Benutzer darf nur seine eigenen Angaben lesen.

## JSON / Code

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "iam:GetUser",
        "iam:ListAccessKeys"
      ],
      "Resource": "arn:aws:iam::KONTO-ID:user/${aws:username}"
    }
  ]
}
```

## Darauf achten

`${aws:username}` ersetzt AWS zur Laufzeit durch den angemeldeten Benutzer.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
