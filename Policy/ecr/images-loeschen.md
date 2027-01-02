# Images löschen

**Stichwörter:** ecr, lifecycle policy, untagged, images aufräumen, expire, Alte Images automatisch löschen

## Wofür

Untagged Images nach 14 Tagen löschen.

## Vorlage

```json
{
  "rules": [
    {
      "rulePriority": 1,
      "description": "Untagged nach 14 Tagen weg",
      "selection": {
        "tagStatus": "untagged",
        "countType": "sinceImagePushed",
        "countUnit": "days",
        "countNumber": 14
      },
      "action": {
        "type": "expire"
      }
    }
  ]
}
```

## Darauf achten

Keine IAM-Policy, sondern Einstellung am Repository (ECR → Repository → Lifecycle Policy).

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
