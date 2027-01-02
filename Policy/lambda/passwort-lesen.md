# Passwort lesen

**Stichwörter:** lambda, secrets manager, getsecretvalue, passwort, datenbank zugang, Funktion darf Passwort lesen (Secret)

## Wofür

Funktion liest ein Secret, z. B. DB-Zugang.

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
      "Sid": "Secret",
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:REGION:KONTO-ID:secret:SECRET-NAME-*"
    }
  ]
}
```

## Darauf achten

Secret-ARNs enden mit `-` und sechs Zufallszeichen, deshalb `-*`. Mit eigenem KMS-Key zusätzlich `kms:Decrypt`.

## Beispiel ausgefüllt

Nur Secret `prod/db-zugang` lesen.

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
      "Sid": "Secret",
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:eu-central-1:111122223333:secret:prod/db-zugang-*"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
