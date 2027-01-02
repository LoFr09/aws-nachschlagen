# Server ansehen

**Stichwörter:** ec2, read only, describe, nur lesen, AmazonEC2ReadOnlyAccess, Darf Server nur ansehen

## Wofür

Lesezugriff auf EC2.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ec2:Describe*",
      "Resource": "*"
    }
  ]
}
```

## Darauf achten

Alternativ verwaltete Policy `AmazonEC2ReadOnlyAccess`.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
