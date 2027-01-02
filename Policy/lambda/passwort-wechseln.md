# Passwort wechseln

**Stichwörter:** lambda, secrets manager, rotation, putsecretvalue, updatesecretversionstage, Funktion darf Passwort wechseln (Rotation)

## Wofür

Ausführungsrolle einer eigenen Rotationsfunktion.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "LogGroupAnlegen",
      "Effect": "Allow",
      "Action": "logs:CreateLogGroup",
      "Resource": "arn:aws:logs:REGION:KONTO-ID:*"
    },
    {
      "Sid": "LogsSchreiben",
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:REGION:KONTO-ID:log-group:/aws/lambda/FUNKTION:*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:DescribeSecret",
        "secretsmanager:GetSecretValue",
        "secretsmanager:PutSecretValue",
        "secretsmanager:UpdateSecretVersionStage"
      ],
      "Resource": "arn:aws:secretsmanager:REGION:KONTO-ID:secret:SECRET-NAME-*"
    },
    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetRandomPassword",
      "Resource": "*"
    }
  ]
}
```

## Darauf achten

Für RDS bietet die Secrets-Manager-Konsole eine fertige Rotationsfunktion samt Rolle an, das ist im Wettkampf schneller.

## Beispiel ausgefüllt

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Funktion `report-schreiber`, Secret `prod/db-zugang`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "LogGroupAnlegen",
      "Effect": "Allow",
      "Action": "logs:CreateLogGroup",
      "Resource": "arn:aws:logs:eu-central-1:111122223333:*"
    },
    {
      "Sid": "LogsSchreiben",
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:eu-central-1:111122223333:log-group:/aws/lambda/report-schreiber:*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:DescribeSecret",
        "secretsmanager:GetSecretValue",
        "secretsmanager:PutSecretValue",
        "secretsmanager:UpdateSecretVersionStage"
      ],
      "Resource": "arn:aws:secretsmanager:eu-central-1:111122223333:secret:prod/db-zugang-*"
    },
    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetRandomPassword",
      "Resource": "*"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
