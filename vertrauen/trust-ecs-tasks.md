# Trust Policy: ECS Tasks

**Stichwörter:** trust, ecs, fargate, task role, task execution role

## Wofür

Rolle für ECS-Tasks (Task Role und Task Execution Role).

## JSON / Code

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ecs-tasks.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

## Darauf achten

Gilt für beide Rollen. Die Execution Role zieht das Image und schreibt Logs, die Task Role ist für den Code im Container.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
