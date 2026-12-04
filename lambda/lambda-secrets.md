# Lambda: Secret lesen

**Stichwörter:** lambda, secrets manager, getsecretvalue, passwort, datenbank zugang

## Wofür

Funktion liest ein Secret, z. B. DB-Zugang.

## JSON / Code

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

Secret-ARNs enden mit einem Bindestrich und sechs Zufallszeichen, deshalb `-*`. Mit eigenem KMS-Key zusätzlich `kms:Decrypt` (siehe `kms/kms-key-nutzen.md`).

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
