# Endpoint Rechte

**Stichwörter:** privatelink, interface endpoint, endpoint policy, secrets manager, privat, VPC, Was über den Endpoint erlaubt ist

## Wofür

Über den Endpoint ist nur ein bestimmtes Secret erreichbar.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:REGION:KONTO-ID:secret:SECRET-NAME-*"
    }
  ]
}
```

## Darauf achten

Interface Endpoints brauchen eine Security Group mit Port 443 eingehend aus der VPC und «Private DNS» eingeschaltet.

## Beispiel ausgefüllt

Nur `prod/db-zugang` über den Endpoint.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Secret `prod/db-zugang`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:eu-central-1:111122223333:secret:prod/db-zugang-*"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
