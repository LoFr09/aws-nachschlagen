# Code ändern

**Stichwörter:** lambda, updatefunctioncode, deploy, codebuild, pipeline, cicd, Deployment, Darf Code der Funktion ändern

## Wofür

Pipeline oder Benutzer darf neuen Code in eine bestehende Funktion laden.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "lambda:UpdateFunctionCode",
        "lambda:GetFunction",
        "lambda:PublishVersion"
      ],
      "Resource": "arn:aws:lambda:REGION:KONTO-ID:function:FUNKTION"
    }
  ]
}
```

## Darauf achten

Wer die Funktion neu erstellt (`CreateFunction`), braucht zusätzlich `iam:PassRole` auf die Ausführungsrolle.

## Beispiel ausgefüllt

CodeBuild darf nur `report-schreiber` neu ausrollen.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Funktion `report-schreiber`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "lambda:UpdateFunctionCode",
        "lambda:GetFunction",
        "lambda:PublishVersion"
      ],
      "Resource": "arn:aws:lambda:eu-central-1:111122223333:function:report-schreiber"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
