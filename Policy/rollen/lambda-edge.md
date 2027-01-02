# Lambda Edge

**Stichwörter:** trust, lambda@edge, cloudfront, edgelambda, Policy, Rolle für Lambda@Edge

## Wofür

Funktionen, die an CloudFront hängen, brauchen zwei Dienste im Trust.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": [
          "lambda.amazonaws.com",
          "edgelambda.amazonaws.com"
        ]
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

## Darauf achten

Lambda@Edge-Funktionen müssen in us-east-1 erstellt werden.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
