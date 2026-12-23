[Startseite](../../README.md) · [CodePipeline](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Pipeline Quelle → Build → Deploy auf ECS (mit imagedefinitions.json)

**Dienst:** CodePipeline · **Stichwörter:** codepipeline, pipeline, ci/cd, source stage, build stage, deploy stage, s3 quelle, codebuild, ecs deploy, imagedefinitions.json, artefakt, artifact store, versioning, automatisch ausrollen

## Ziel

Die Pipeline `webshop-pipeline` startet, sobald eine neue `source.zip` im Bucket liegt. CodeBuild baut und pusht das Image, schreibt `imagedefinitions.json`, und die Deploy-Stage rollt das Image im Service `webshop-api` aus.

## Voraussetzungen

- Laufender ECS-Service mit Container `webshop`, siehe [../ecs/service-hinter-alb-zwei-az.md](../ecs/service-hinter-alb-zwei-az.md).
- `buildspec.yml` **Variante 2** (mit `imagedefinitions.json` und `artifacts`), siehe [../codebuild/buildspec-docker-ecr.md](../codebuild/buildspec-docker-ecr.md).
- Quell-Bucket `firma-pipeline-quelle` mit **Versioning an**. Die S3-Source-Action verlangt einen versionierten Bucket.
- `source.zip` mit `Dockerfile`, `buildspec.yml`, `index.html` direkt im ZIP.

## Schritte in der Konsole

1. CodePipeline, **Create pipeline**, **Build custom pipeline**, Next.
2. Pipeline name `webshop-pipeline`, Pipeline type **V2**. Service role: neue Rolle anlegen lassen. Next.
3. Source: Source provider **Amazon S3**, Bucket `firma-pipeline-quelle`, S3 object key `source.zip`. Change detection: die Konsole legt eine EventBridge-Regel an, die bei neuer Datei startet. Next.
4. Build: Build provider **AWS CodeBuild**, **Create project**: Name `webshop-pipeline-build`, Managed image, Amazon Linux, Standard, Image `aws/codebuild/amazonlinux-x86_64-standard:5.0`, **Privileged-Häkchen setzen**, Buildspec aus der Quelle. **Continue to CodePipeline**. Next.
5. Deploy: Deploy provider **Amazon ECS**, Cluster `webshop-cluster`, Service `webshop-api`, Image definitions file `imagedefinitions.json` (leer lassen = Standardname). Next.
6. Review, **Create pipeline**. Die Pipeline läuft sofort einmal los.
7. Der erste Build scheitert meist, weil die neue CodeBuild-Rolle (`codebuild-webshop-pipeline-build-service-role`) keine ECR-Rechte hat. In IAM ECR-Push-Rechte für `webshop` ergänzen, dann in der Pipeline **Release change**.

## Schritte mit der CLI

Hier ein eigenes CodeBuild-Projekt mit Quelle und Artefakt `CODEPIPELINE`. Rollen-Policys: Build-Rolle wie in [../codebuild/projekt-docker-image-nach-ecr.md](../codebuild/projekt-docker-image-nach-ecr.md), dazu Lesen/Schreiben im Artefakt-Bucket. Pipeline-Rolle `webshop-pipeline-role` mit den Policys unten (S3 Quelle und Artefakte, CodeBuild starten, ECS deployen, PassRole für die Execution Role).

```bash
export AWS_REGION=eu-central-1

# 1. Versioning am Quell-Bucket, Bucket für Pipeline-Artefakte
aws s3api put-bucket-versioning --bucket firma-pipeline-quelle \
  --versioning-configuration Status=Enabled
aws s3api create-bucket --bucket firma-pipeline-artefakte \
  --create-bucket-configuration LocationConstraint=eu-central-1

# 2. CodeBuild-Projekt für die Pipeline
aws codebuild create-project --name webshop-pipeline-build \
  --source type=CODEPIPELINE --artifacts type=CODEPIPELINE \
  --environment type=LINUX_CONTAINER,image=aws/codebuild/amazonlinux-x86_64-standard:5.0,computeType=BUILD_GENERAL1_SMALL,privilegedMode=true \
  --service-role arn:aws:iam::111122223333:role/webshop-build-role

# 3. Pipeline aus Datei anlegen
aws codepipeline create-pipeline --cli-input-json file://pipeline.json
```

`pipeline.json`:

```json
{
  "pipeline": {
    "name": "webshop-pipeline",
    "pipelineType": "V2",
    "roleArn": "arn:aws:iam::111122223333:role/webshop-pipeline-role",
    "artifactStore": { "type": "S3", "location": "firma-pipeline-artefakte" },
    "stages": [
      {
        "name": "Source",
        "actions": [
          {
            "name": "Source",
            "actionTypeId": { "category": "Source", "owner": "AWS", "provider": "S3", "version": "1" },
            "runOrder": 1,
            "configuration": { "S3Bucket": "firma-pipeline-quelle", "S3ObjectKey": "source.zip" },
            "outputArtifacts": [ { "name": "SourceArtifact" } ]
          }
        ]
      },
      {
        "name": "Build",
        "actions": [
          {
            "name": "Build",
            "actionTypeId": { "category": "Build", "owner": "AWS", "provider": "CodeBuild", "version": "1" },
            "runOrder": 1,
            "configuration": { "ProjectName": "webshop-pipeline-build" },
            "inputArtifacts": [ { "name": "SourceArtifact" } ],
            "outputArtifacts": [ { "name": "BuildArtifact" } ]
          }
        ]
      },
      {
        "name": "Deploy",
        "actions": [
          {
            "name": "Deploy",
            "actionTypeId": { "category": "Deploy", "owner": "AWS", "provider": "ECS", "version": "1" },
            "runOrder": 1,
            "configuration": {
              "ClusterName": "webshop-cluster",
              "ServiceName": "webshop-api",
              "FileName": "imagedefinitions.json"
            },
            "inputArtifacts": [ { "name": "BuildArtifact" } ]
          }
        ]
      }
    ]
  }
}
```

Ohne `PollForSourceChanges` fragt die per CLI gebaute Pipeline den Bucket selbst regelmässig ab (Polling). Die Konsole baut stattdessen eine EventBridge-Regel. Für einen sofortigen Lauf: `aws codepipeline start-pipeline-execution --name webshop-pipeline`.

## Prüfen, ob es geht

```bash
# Neue Version hochladen, das löst die Pipeline aus
aws s3 cp source.zip s3://firma-pipeline-quelle/source.zip

# Status jeder Stage
aws codepipeline get-pipeline-state --name webshop-pipeline \
  --query 'stageStates[].{Stage:stageName,Status:latestExecution.status}' --output table

# Läufe
aws codepipeline list-pipeline-executions --pipeline-name webshop-pipeline \
  --query 'pipelineExecutionSummaries[:3].[status,startTime]' --output table

# Service nutzt eine neue Revision mit neuem Image
aws ecs describe-services --cluster webshop-cluster --services webshop-api \
  --query 'services[0].taskDefinition' --output text
```

Erwartet: alle drei Stages `Succeeded`, neue Task-Definition-Revision im Service, im ECR ein neues `build-<Nummer>`-Tag.

## Typische Fehler

- Source-Stage scheitert → Bucket ohne Versioning, falscher Key, oder Pipeline-Rolle ohne `s3:GetObjectVersion` → Versioning an, Key genau `source.zip`.
- Build scheitert beim Docker-Login/-Push → CodeBuild-Rolle ohne ECR-Rechte → ECR-Push ergänzen.
- Build scheitert mit Fehler zum Docker-Daemon → Privileged mode aus → im CodeBuild-Projekt einschalten.
- Deploy meldet, `imagedefinitions.json` fehle → buildspec ohne `artifacts: files: - imagedefinitions.json`, oder Build-Action ohne Output-Artefakt → beides ergänzen.
- Deploy läuft, aber der Service tauscht nichts aus oder scheitert → `name` in `imagedefinitions.json` ist nicht der Container-Name der Task Definition → `webshop` nehmen.
- Deploy scheitert mit `iam:PassRole` → Pipeline-Rolle darf die Execution Role nicht weitergeben → PassRole für `ecsTaskExecutionRole` (und Task Role) ergänzen.
- Eine von Hand registrierte neue Task-Definition-Revision wird ignoriert → die Deploy-Action baut ihre Revision aus der Revision, die der Service gerade nutzt → Service zuerst auf die gewünschte Revision stellen.
- Pipeline startet nicht von selbst → bei der CLI-Pipeline Polling abwarten oder `start-pipeline-execution`; bei der Konsolen-Pipeline die EventBridge-Regel prüfen.

## Aufräumen

1. `aws codepipeline delete-pipeline --name webshop-pipeline`
2. CodeBuild-Projekt löschen: `aws codebuild delete-project --name webshop-pipeline-build`
3. Artefakt-Bucket und Quell-Bucket leeren (alle Versionen) und löschen.
4. Rollen der Pipeline und des Builds löschen (zuerst Policys lösen).
5. Bei einer Konsolen-Pipeline die angelegte EventBridge-Regel prüfen und löschen, falls sie bleibt.
6. ECS-Service und ECR wie in den jeweiligen Anleitungen.

## Passende Policys

- [CodePipeline startet CodeBuild](../../Policy/codebuild/codepipeline-build-starten.md)
- [ECS Service deployen](../../Policy/ecs/ecs-service-deployen.md)
- [CodeBuild Grundrechte](../../Policy/codebuild/codebuild-grundrechte.md)
- [ECR Push](../../Policy/ecr/ecr-push.md)
- [Trust Policy CodePipeline](../../Policy/vertrauen/trust-codepipeline.md)
- [Trust Policy CodeBuild](../../Policy/vertrauen/trust-codebuild.md)
- [iam:PassRole](../../Policy/iam/iam-passrole.md)
