# Container öffnen

**Stichwörter:** ecs exec, execute-command, ssmmessages, shell, container debuggen, Darf in den Container einsteigen

## Wofür

Task Role für `aws ecs execute-command`.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ssmmessages:CreateControlChannel",
        "ssmmessages:CreateDataChannel",
        "ssmmessages:OpenControlChannel",
        "ssmmessages:OpenDataChannel"
      ],
      "Resource": "*"
    }
  ]
}
```

## Darauf achten

Gehört an die **Task Role**. Am Service zusätzlich `enableExecuteCommand` einschalten und Tasks neu starten.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
