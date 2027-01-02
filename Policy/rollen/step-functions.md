# Step Functions

**Stichwörter:** trust, assume role, vertrauen, step functions, state machine, workflow, Policy, Rolle für Step Functions

## Wofür

Rolle, die Step Functions übernehmen darf.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "states.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

## Beispiel

Die Rolle darf nur von `states.amazonaws.com` übernommen werden.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
