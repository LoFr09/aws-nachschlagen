# Version veröffentlichen

**Stichwörter:** ecs, updateservice, registertaskdefinition, deploy, codepipeline, passrole, Stand, Darf neue Container-Version veröffentlichen

## Wofür

Pipeline darf eine neue Task Definition registrieren und den Service aktualisieren.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ecs:RegisterTaskDefinition",
        "ecs:DescribeTaskDefinition"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ecs:UpdateService",
        "ecs:DescribeServices"
      ],
      "Resource": "arn:aws:ecs:REGION:KONTO-ID:service/CLUSTER/SERVICE"
    },
    {
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "iam:PassedToService": "ecs-tasks.amazonaws.com"
        }
      }
    }
  ]
}
```

## Darauf achten

`RegisterTaskDefinition` kennt keine Ressourcen-Einschränkung. PassRole, weil die Task Definition Rollen enthält.

## Beispiel ausgefüllt

Nur Service `webshop-api` im Cluster `webshop-cluster`.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Cluster `webshop-cluster`, ECS-Service `webshop-api`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ecs:RegisterTaskDefinition",
        "ecs:DescribeTaskDefinition"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ecs:UpdateService",
        "ecs:DescribeServices"
      ],
      "Resource": "arn:aws:ecs:eu-central-1:111122223333:service/webshop-cluster/webshop-api"
    },
    {
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "iam:PassedToService": "ecs-tasks.amazonaws.com"
        }
      }
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
