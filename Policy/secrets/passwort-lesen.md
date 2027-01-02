# Passwort lesen

**Stichwörter:** secrets manager, getsecretvalue, secret, passwort, Darf ein Passwort lesen (Secret)

## Wofür

Genau ein Secret lesen.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue",
        "secretsmanager:DescribeSecret"
      ],
      "Resource": "arn:aws:secretsmanager:REGION:KONTO-ID:secret:SECRET-NAME-*"
    }
  ]
}
```

## Darauf achten

`-*` wegen des Zufalls-Suffixes im ARN.

## Beispiel ausgefüllt

Nur `prod/db-zugang`.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Secret `prod/db-zugang`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue",
        "secretsmanager:DescribeSecret"
      ],
      "Resource": "arn:aws:secretsmanager:eu-central-1:111122223333:secret:prod/db-zugang-*"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
