# Passwort lesen

**Stichwörter:** ecs, secrets, task definition, valuefrom, secretsmanager, ssm, umgebungsvariable, Container bekommt Passwörter beim Start

## Wofür

Execution Role zusätzlich: Secrets und Parameter als Umgebungsvariablen einsetzen.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:REGION:KONTO-ID:secret:SECRET-NAME-*"
    },
    {
      "Effect": "Allow",
      "Action": "ssm:GetParameters",
      "Resource": "arn:aws:ssm:REGION:KONTO-ID:parameter/app/*"
    }
  ]
}
```

## Darauf achten

Gehört an die **Execution Role**, nicht an die Task Role. Mit eigenem KMS-Key zusätzlich `kms:Decrypt`.

## Beispiel ausgefüllt

Container bekommt `prod/db-zugang` und alle Parameter unter `/app/`.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Secret `prod/db-zugang`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:eu-central-1:111122223333:secret:prod/db-zugang-*"
    },
    {
      "Effect": "Allow",
      "Action": "ssm:GetParameters",
      "Resource": "arn:aws:ssm:eu-central-1:111122223333:parameter/app/*"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
