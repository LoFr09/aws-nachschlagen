# Trust Policy: CodePipeline

**Stichwörter:** trust, codepipeline, pipeline, ci/cd

## Wofür

Servicerolle für eine Pipeline.

## JSON / Code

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

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
