# Eigenes Passwort

**Stichwörter:** iam, changepassword, passwort ändern, password policy, Darf eigenes Passwort ändern

## Wofür

Benutzer darf sein eigenes Passwort ändern.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "iam:ChangePassword",
      "Resource": "arn:aws:iam::KONTO-ID:user/${aws:username}"
    },
    {
      "Effect": "Allow",
      "Action": "iam:GetAccountPasswordPolicy",
      "Resource": "*"
    }
  ]
}
```

## Darauf achten

Alternativ verwaltete Policy `IAMUserChangePassword`.

## Beispiel ausgefüllt

Eingesetzt: Konto `111122223333`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "iam:ChangePassword",
      "Resource": "arn:aws:iam::111122223333:user/${aws:username}"
    },
    {
      "Effect": "Allow",
      "Action": "iam:GetAccountPasswordPolicy",
      "Resource": "*"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
