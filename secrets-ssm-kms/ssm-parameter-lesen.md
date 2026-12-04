# SSM Parameter Store: Parameter lesen

**Stichwörter:** ssm, parameter store, getparameter, konfiguration, securestring

## Wofür

Lesen aller Parameter unter `/app/`.

## JSON / Code

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ssm:GetParameter",
        "ssm:GetParameters",
        "ssm:GetParametersByPath"
      ],
      "Resource": "arn:aws:ssm:REGION:KONTO-ID:parameter/app/*"
    }
  ]
}
```

## Darauf achten

Im ARN fehlt der führende Schrägstrich: Parameter `/app/db` wird zu `parameter/app/db`. SecureString mit eigenem Key braucht zusätzlich `kms:Decrypt`.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
