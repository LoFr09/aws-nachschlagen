# Images hochladen

**Stichwörter:** ecr, docker push, image hochladen, repository, codebuild, Darf Images hochladen

## Wofür

Erlaubt das Hochladen von Images in ein Repository.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Login",
      "Effect": "Allow",
      "Action": "ecr:GetAuthorizationToken",
      "Resource": "*"
    },
    {
      "Sid": "Push",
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

`GetAuthorizationToken` geht nur mit `*`. Login: `aws ecr get-login-password --region REGION | docker login --username AWS --password-stdin KONTO-ID.dkr.ecr.REGION.amazonaws.com`.

## Beispiel ausgefüllt

Push nur nach `webshop`.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, ECR-Repository `webshop`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Login",
      "Effect": "Allow",
      "Action": "ecr:GetAuthorizationToken",
      "Resource": "*"
    },
    {
      "Sid": "Push",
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
