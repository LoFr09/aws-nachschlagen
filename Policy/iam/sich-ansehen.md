# Sich ansehen

**Stichwörter:** iam, getuser, eigener user, aws:username, variable, Benutzer, Darf sich selbst ansehen

## Wofür

Jeder Benutzer darf nur seine eigenen Angaben lesen.

## Vorlage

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

## Beispiel ausgefüllt

`anna` sieht nur `anna`.

Eingesetzt: Konto `111122223333`.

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
      "Resource": "arn:aws:iam::111122223333:user/${aws:username}"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
