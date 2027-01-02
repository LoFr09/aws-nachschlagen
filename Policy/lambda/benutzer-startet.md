# Benutzer startet

**Stichwörter:** lambda, invokefunction, aufrufen, invoke, benutzer, Benutzer darf die Funktion starten

## Wofür

Ein Benutzer oder eine Rolle darf genau eine Funktion aufrufen.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "lambda:InvokeFunction",
      "Resource": "arn:aws:lambda:REGION:KONTO-ID:function:FUNKTION"
    }
  ]
}
```

## Darauf achten

Für Versionen und Aliase zusätzlich `function:FUNKTION:*`.

## Beispiel ausgefüllt

Nur `report-schreiber` aufrufen.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Funktion `report-schreiber`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "lambda:InvokeFunction",
      "Resource": "arn:aws:lambda:eu-central-1:111122223333:function:report-schreiber"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
