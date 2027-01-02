# API startet

**Stichwörter:** lambda, api gateway, rest api, http api, invokefunction, execute-api, Resource, Policy, API darf die Funktion starten

## Wofür

Eine API darf die Funktion aufrufen.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "apigateway",
      "Effect": "Allow",
      "Principal": {
        "Service": "apigateway.amazonaws.com"
      },
      "Action": "lambda:InvokeFunction",
      "Resource": "arn:aws:lambda:REGION:KONTO-ID:function:FUNKTION",
      "Condition": {
        "ArnLike": {
          "AWS:SourceArn": "arn:aws:execute-api:REGION:KONTO-ID:API-ID/*"
        }
      }
    }
  ]
}
```

## Darauf achten

Die Konsole setzt das beim Verknüpfen der Integration selbst.

## Beispiel ausgefüllt

Nur API `a1b2c3d4e5` darf `report-schreiber` aufrufen.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Funktion `report-schreiber`, API `a1b2c3d4e5`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "apigateway",
      "Effect": "Allow",
      "Principal": {
        "Service": "apigateway.amazonaws.com"
      },
      "Action": "lambda:InvokeFunction",
      "Resource": "arn:aws:lambda:eu-central-1:111122223333:function:report-schreiber",
      "Condition": {
        "ArnLike": {
          "AWS:SourceArn": "arn:aws:execute-api:eu-central-1:111122223333:a1b2c3d4e5/*"
        }
      }
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
