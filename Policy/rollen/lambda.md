# Lambda

**Stichwörter:** trust, assume role, vertrauen, lambda, ausführungsrolle, execution role, Policy, Rolle für Lambda

## Wofür

Rolle, die Lambda übernehmen darf.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "lambda.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

## Darauf achten

Kommt unter «Trust relationships» der Rolle. In der Konsole: Rolle erstellen → AWS service → Lambda.

## Beispiel

Die Rolle darf nur von `lambda.amazonaws.com` übernommen werden.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
