# CodePipeline: CodeBuild starten und Artefakte lesen

**Stichwörter:** codepipeline, codebuild, startbuild, batchgetbuilds, artefakte

## Wofür

Rechte der Pipeline-Rolle für eine Build-Stufe.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "codebuild:StartBuild",
        "codebuild:BatchGetBuilds"
      ],
      "Resource": "arn:aws:codebuild:REGION:KONTO-ID:project/PROJEKT"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:GetObjectVersion",
        "s3:PutObject",
        "s3:GetBucketVersioning"
      ],
      "Resource": [
        "arn:aws:s3:::ARTEFAKT-BUCKET",
        "arn:aws:s3:::ARTEFAKT-BUCKET/*"
      ]
    }
  ]
}
```

## Darauf achten

Die Konsole erzeugt die Pipeline-Rolle mit diesen Rechten selbst, wenn du sie dort anlegst.

## Beispiel ausgefüllt

Pipeline startet nur `webshop-build`.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Artefakt-Bucket `firma-pipeline-artefakte`, CodeBuild-Projekt `webshop-build`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "codebuild:StartBuild",
        "codebuild:BatchGetBuilds"
      ],
      "Resource": "arn:aws:codebuild:eu-central-1:111122223333:project/webshop-build"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:GetObjectVersion",
        "s3:PutObject",
        "s3:GetBucketVersioning"
      ],
      "Resource": [
        "arn:aws:s3:::firma-pipeline-artefakte",
        "arn:aws:s3:::firma-pipeline-artefakte/*"
      ]
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
