# IAM: Rolle an einen Dienst übergeben (PassRole)

**Stichwörter:** iam, passrole, rolle zuweisen, lambda erstellen, accessdenied passrole

## Wofür

Benutzer darf eine bestimmte Rolle nur an Lambda übergeben.

## JSON / Code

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

IAM-ARNs haben keine Region (`iam::` mit zwei Doppelpunkten).

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
