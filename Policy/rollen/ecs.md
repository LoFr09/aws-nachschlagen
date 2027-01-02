# ECS

**Stichwörter:** trust, assume role, vertrauen, ecs, fargate, task role, task execution role, Policy, Tasks, Rolle für Container (ECS)

## Wofür

Rolle, die ECS Tasks übernehmen darf.

## Vorlage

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

Gilt für Task Role und Task Execution Role.

## Beispiel

Die Rolle darf nur von `ecs-tasks.amazonaws.com` übernommen werden.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
