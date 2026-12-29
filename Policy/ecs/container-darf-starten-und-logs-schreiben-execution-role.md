# Container darf starten und Logs schreiben (Execution Role)

**Stichwörter:** ecs, fargate, execution role, ecr pull, image ziehen, logs, AmazonECSTaskExecutionRolePolicy

## Wofür

Rolle, mit der ECS das Image aus ECR zieht und Logs schreibt.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ecr:GetAuthorizationToken",
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "*"
    }
  ]
}
```

## Darauf achten

Entspricht der verwalteten Policy `AmazonECSTaskExecutionRolePolicy`, die nimmst du am schnellsten. Trust Policy: `Policy/rollen/rolle-fuer-container-ecs.md`.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
