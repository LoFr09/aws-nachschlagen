# ECR Repository Policy: anderes Konto darf ziehen

**Stichwörter:** ecr, repository policy, cross account, anderes konto, pull

## Wofür

Ein fremdes Konto darf Images aus dem Repository ziehen.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "FremdesKontoPull",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::ANDERES-KONTO:root"
      },
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage"
      ]
    }
  ]
}
```

## Darauf achten

Repository-Policy (ECR → Repository → Permissions) hat kein `Resource`, sie gilt für das Repository selbst.

## Beispiel ausgefüllt

Konto 444455556666 darf aus `webshop` ziehen.

Eingesetzt: fremdes Konto `444455556666`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "FremdesKontoPull",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::444455556666:root"
      },
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage"
      ]
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
