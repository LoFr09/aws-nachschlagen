# CodeBuild Rechte

**Stichwörter:** codebuild, build, logs, artefakte, s3, ecr, docker, ECR-Push, CodeBuild darf bauen und Images hochladen

## Wofür

Servicerolle für ein Build-Projekt, das Logs schreibt, Artefakte nach S3 legt und ein Image pusht.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Logs",
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:REGION:KONTO-ID:log-group:/aws/codebuild/PROJEKT*"
    },
    {
      "Sid": "Artefakte",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::ARTEFAKT-BUCKET/*"
    },
    {
      "Sid": "EcrLogin",
      "Effect": "Allow",
      "Action": "ecr:GetAuthorizationToken",
      "Resource": "*"
    },
    {
      "Sid": "EcrPush",
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:InitiateLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:CompleteLayerUpload",
        "ecr:PutImage"
      ],
      "Resource": "arn:aws:ecr:REGION:KONTO-ID:repository/REPO-NAME"
    }
  ]
}
```

## Darauf achten

Für Docker-Builds im Projekt «Privileged» einschalten. Schneller: Die Konsole legt die Servicerolle an, dann nur ECR ergänzen.

## Beispiel ausgefüllt

Projekt `webshop-build` pusht nach `webshop` und legt Artefakte in `firma-pipeline-artefakte`.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Artefakt-Bucket `firma-pipeline-artefakte`, ECR-Repository `webshop`, CodeBuild-Projekt `webshop-build`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Logs",
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:eu-central-1:111122223333:log-group:/aws/codebuild/webshop-build*"
    },
    {
      "Sid": "Artefakte",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::firma-pipeline-artefakte/*"
    },
    {
      "Sid": "EcrLogin",
      "Effect": "Allow",
      "Action": "ecr:GetAuthorizationToken",
      "Resource": "*"
    },
    {
      "Sid": "EcrPush",
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:InitiateLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:CompleteLayerUpload",
        "ecr:PutImage"
      ],
      "Resource": "arn:aws:ecr:eu-central-1:111122223333:repository/webshop"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
