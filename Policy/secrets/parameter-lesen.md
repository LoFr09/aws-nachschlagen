# Parameter lesen

**Stichwörter:** ssm, parameter store, getparameter, konfiguration, securestring, Darf gespeicherte Werte lesen (Parameter Store)

## Wofür

Lesen aller Parameter unter `/app/`.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Einzeln",
      "Effect": "Allow",
      "Action": [
        "ssm:GetParameter",
        "ssm:GetParameters"
      ],
      "Resource": "arn:aws:ssm:REGION:KONTO-ID:parameter/app/*"
    },
    {
      "Sid": "NachPfad",
      "Effect": "Allow",
      "Action": "ssm:GetParametersByPath",
      "Resource": [
        "arn:aws:ssm:REGION:KONTO-ID:parameter/app",
        "arn:aws:ssm:REGION:KONTO-ID:parameter/app/*"
      ]
    }
  ]
}
```

## Darauf achten

Im ARN fehlt der führende Schrägstrich: Parameter `/app/db` wird zu `parameter/app/db`. `GetParametersByPath` wird gegen den abgefragten Pfad geprüft, deshalb steht `parameter/app` ohne `/*` zusätzlich drin. SecureString mit eigenem Key braucht zusätzlich `kms:Decrypt`.

## Beispiel ausgefüllt

`/app/db-host` und `/app/port` lesbar, `/prod/geheim` nicht.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Einzeln",
      "Effect": "Allow",
      "Action": [
        "ssm:GetParameter",
        "ssm:GetParameters"
      ],
      "Resource": "arn:aws:ssm:eu-central-1:111122223333:parameter/app/*"
    },
    {
      "Sid": "NachPfad",
      "Effect": "Allow",
      "Action": "ssm:GetParametersByPath",
      "Resource": [
        "arn:aws:ssm:eu-central-1:111122223333:parameter/app",
        "arn:aws:ssm:eu-central-1:111122223333:parameter/app/*"
      ]
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
