# PassRole

**Stichwörter:** iam, passrole, rolle zuweisen, lambda erstellen, accessdenied passrole, iam:passedtoservice, Dienst, Darf eine Rolle weitergeben (PassRole)

## Wofür

Benutzer darf eine bestimmte Rolle nur an Lambda übergeben.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::KONTO-ID:role/ROLLE",
      "Condition": {
        "StringEquals": {
          "iam:PassedToService": "lambda.amazonaws.com"
        }
      }
    }
  ]
}
```

## Darauf achten

IAM-ARNs haben keine Region (`iam::`).

## Beispiel ausgefüllt

Nur `lambda-report-rolle` und nur an Lambda.

Eingesetzt: Konto `111122223333`, Rolle `lambda-report-rolle`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::111122223333:role/lambda-report-rolle",
      "Condition": {
        "StringEquals": {
          "iam:PassedToService": "lambda.amazonaws.com"
        }
      }
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
