[Startseite](../../README.md) · [CodePipeline](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Pipeline Quelle → Build → Deploy auf ECS (mit imagedefinitions.json)

**Dienst:** CodePipeline · **Stichwörter:** codepipeline, pipeline, ci/cd, source stage, build stage, deploy stage, s3 quelle, codebuild, ecs deploy, imagedefinitions.json, artefakt, artifact store, versioning, automatisch ausrollen

## Ziel
Eine Pipeline ist ein Fliessband. Neue Datei in S3 → CodeBuild baut das Image → ECS (Container-Dienst) startet damit neue Container.

## Voraussetzungen
- Laufender [ECS-Service](../ecs/service-hinter-alb-zwei-az.md) mit Container `webshop`.
- S3-Bucket mit **Versioning an**: Bucket → **Properties** → **Bucket Versioning** → **Edit** → **Enable**.
- Darin `source.zip` mit `Dockerfile`, [`buildspec.yml`](../codebuild/buildspec-docker-ecr.md) (mit dem Teil für ECS) und `index.html`, ohne Ordner.

## Schritte in der Konsole
1. CodePipeline → **Create pipeline** → **Build custom pipeline** → Next.
2. `webshop-pipeline`, Typ **V2**, neue Service role → Next.
3. Source: **Amazon S3**, Bucket, S3 object key `source.zip` → Next.
4. Build: **AWS CodeBuild** → **Create project** → `webshop-pipeline-build`, Managed image, Amazon Linux, Standard, `aws/codebuild/amazonlinux-x86_64-standard:5.0`.
5. **Privileged** ankreuzen → **Continue to CodePipeline** → Next.
6. Deploy: **Amazon ECS**, Cluster `webshop-cluster`, Service `webshop-api`, Datei `imagedefinitions.json` → Next → **Create pipeline**.
7. Der erste Build wird meist rot. IAM → Rolle `codebuild-webshop-pipeline-build-service-role` → [ECR-Push-Rechte](../../Policy/ecr/ecr-push.md) anhängen.
8. Pipeline → **Release change**.

## Prüfen
Neue `source.zip` hochladen. Alle drei Stufen werden **Succeeded**, der Service zeigt neue Tasks.

## Typische Fehler
- Source rot → Versioning aus oder Dateiname falsch.
- Build rot → ECR-Rechte oder **Privileged** fehlen.
- Deploy rot → Containername in der buildspec falsch, `artifacts` fehlt, oder der Pipeline-Rolle fehlt [`iam:PassRole`](../../Policy/iam/iam-passrole.md).
- Startet nicht von selbst → EventBridge-Regel prüfen.

## Aufräumen
Pipeline, CodeBuild-Projekt, EventBridge-Regel, beide Buckets (mit allen Versionen) und Rollen löschen. ECS und Load Balancer kosten laufend.

## Mehr dazu
[Pipeline: Fehler finden](pipeline-starten-und-fehler-finden.md) · [Policy: ECS deployen](../../Policy/ecs/ecs-service-deployen.md) · [Policy: Build starten](../../Policy/codebuild/codepipeline-build-starten.md)
