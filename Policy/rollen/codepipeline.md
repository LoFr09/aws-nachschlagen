# CodePipeline

**Stichwörter:** trust, assume role, vertrauen, codepipeline, pipeline, ci/cd, Policy, Rolle für CodePipeline

## Wofür

Rolle, die CodePipeline übernehmen darf.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "codepipeline.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

## Darauf achten

Schneller: Die Konsole legt die Pipeline-Rolle beim Erstellen selbst an.

## Beispiel

Die Rolle darf nur von `codepipeline.amazonaws.com` übernommen werden.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
