# S3 Replikation

**Stichwörter:** trust, assume role, vertrauen, s3, replikation, replication, Policy, Rolle für S3-Kopien (Replikation)

## Wofür

Rolle, die S3 (Replikation) übernehmen darf.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "s3.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

## Beispiel

Die Rolle darf nur von `s3.amazonaws.com` übernommen werden.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
