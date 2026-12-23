[Startseite](../../README.md) · [CodeBuild](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# CodeBuild-Projekt anlegen, das ein Docker-Image baut und nach ECR pusht (Privileged Mode)

**Dienst:** CodeBuild · **Stichwörter:** codebuild, build projekt, create-project, privileged mode, privilegiert, docker, ecr push, service role, s3 quelle, source.zip, start-build, build log, managed image

## Ziel

Ein CodeBuild-Projekt `webshop-build` holt `source.zip` aus S3, baut darin mit der `buildspec.yml` ein Docker-Image und pusht es nach `webshop`.

## Voraussetzungen

- Repository `webshop`, siehe [../ecr/repository-anlegen-image-pushen.md](../ecr/repository-anlegen-image-pushen.md).
- `buildspec.yml` (Variante 1), siehe [buildspec-docker-ecr.md](buildspec-docker-ecr.md).
- S3-Bucket für die Quelle, hier `firma-pipeline-quelle` (Bucket-Namen sind weltweit eindeutig, wenn belegt, ein Suffix anhängen). Für eine spätere Pipeline Versioning einschalten.
- `source.zip` enthält **direkt** `Dockerfile`, `buildspec.yml` und die kopierten Dateien, keinen Ordner darüber.

```bash
zip source.zip Dockerfile buildspec.yml index.html
```

## Schritte in der Konsole

1. CodeBuild, **Build projects**, **Create build project**.
2. Project name: `webshop-build`.
3. Source: Source provider **Amazon S3**, Bucket `firma-pipeline-quelle`, S3 object key `source.zip`.
4. Environment: Provisioning model **On-demand**, Environment image **Managed image**, Compute **EC2**, Operating system Amazon Linux, Runtime Standard, Image `aws/codebuild/amazonlinux-x86_64-standard:5.0`, Image version: neueste.
5. **Privileged**: Häkchen bei «Enable this flag if you want to build Docker images or want your builds to get elevated privileges». Ohne das scheitert jeder `docker`-Befehl.
6. Service role: **New service role** (Name z. B. `codebuild-webshop-build-service-role`) oder eine bestehende Rolle.
7. Buildspec: **Use a buildspec file**.
8. Artifacts: **No artifacts** (das Ergebnis ist das Image in ECR).
9. Logs: CloudWatch logs angekreuzt lassen.
10. **Create build project**.
11. Die neue Service Role in IAM öffnen und ECR-Push-Rechte für `webshop` ergänzen (Policy-Link unten). Die Konsole gibt der neuen Rolle Logs und S3, aber kein ECR-Push.
12. **Start build**. Im Build die Phasen und das Log ansehen.

## Schritte mit der CLI

Rollen-Policy als `build-policy.json` (aus [../../Policy/codebuild/codebuild-grundrechte.md](../../Policy/codebuild/codebuild-grundrechte.md), Platzhalter ersetzen; für die Quelle `s3:GetObject` und `s3:GetObjectVersion` auf `arn:aws:s3:::firma-pipeline-quelle/*`).

```bash
export AWS_REGION=eu-central-1

# 1. Quelle hochladen
aws s3 cp source.zip s3://firma-pipeline-quelle/source.zip

# 2. Service Role (Trust: codebuild.amazonaws.com)
aws iam create-role --role-name webshop-build-role \
  --assume-role-policy-document file://trust-codebuild.json
aws iam put-role-policy --role-name webshop-build-role \
  --policy-name webshop-build --policy-document file://build-policy.json
ROLE_ARN=$(aws iam get-role --role-name webshop-build-role --query Role.Arn --output text)

# 3. Projekt mit Privileged Mode
aws codebuild create-project --name webshop-build \
  --source type=S3,location=firma-pipeline-quelle/source.zip \
  --artifacts type=NO_ARTIFACTS \
  --environment type=LINUX_CONTAINER,image=aws/codebuild/amazonlinux-x86_64-standard:5.0,computeType=BUILD_GENERAL1_SMALL,privilegedMode=true \
  --service-role $ROLE_ARN

# 4. Build starten und ID merken
BUILD_ID=$(aws codebuild start-build --project-name webshop-build --query build.id --output text)

# 5. Status abfragen (wiederholen, bis nicht mehr IN_PROGRESS)
aws codebuild batch-get-builds --ids $BUILD_ID \
  --query 'builds[0].{Status:buildStatus,Phase:currentPhase}'
```

## Prüfen, ob es geht

```bash
# Build-Status und fehlgeschlagene Phase
aws codebuild batch-get-builds --ids $BUILD_ID \
  --query 'builds[0].{Status:buildStatus,Phasen:phases[].[phaseType,phaseStatus]}'

# Build-Log (CloudWatch). Die Log-Gruppe steht im Build selbst (Beispiel in der CLI-Hilfe: /aws/codebuild/<projekt>)
LOG_GROUP=$(aws codebuild batch-get-builds --ids $BUILD_ID --query 'builds[0].logs.groupName' --output text)
aws logs tail $LOG_GROUP --since 30m

# Image in ECR
aws ecr describe-images --repository-name webshop --query 'imageDetails[].imageTags'
```

Erwartet: `Status` = `SUCCEEDED`, im ECR ein neues Tag `build-1`.

## Typische Fehler

- Fehler zum Docker-Daemon beim ersten `docker`-Befehl → Privileged mode aus → im Projekt unter Environment einschalten (Edit, Environment).
- `AccessDenied` bei `ecr:GetAuthorizationToken` oder beim Push → Service Role ohne ECR-Rechte → ECR-Push-Policy ergänzen, Resource ist das Repository `webshop`.
- Quelle kann nicht geladen werden (`DOWNLOAD_SOURCE` FAILED) → falscher Bucket/Key oder Rolle ohne `s3:GetObject` → Pfad `bucket/source.zip` und Rolle prüfen.
- buildspec nicht gefunden → `buildspec.yml` liegt im ZIP in einem Unterordner → ZIP aus den Dateien selbst bauen, nicht aus dem Ordner.
- Erst das Build-Log lesen, dann suchen: Die fehlgeschlagene Phase und die letzte Zeile davor nennen die Ursache.

## Aufräumen

1. `aws codebuild delete-project --name webshop-build`
2. Log-Gruppe löschen: `aws logs delete-log-group --log-group-name $LOG_GROUP`
3. Rolle: `aws iam delete-role-policy --role-name webshop-build-role --policy-name webshop-build`, dann `aws iam delete-role --role-name webshop-build-role`
4. Quelle im Bucket löschen, Bucket leeren und löschen (bei Versioning alle Versionen).

## Passende Policys

- [CodeBuild Grundrechte](../../Policy/codebuild/codebuild-grundrechte.md)
- [ECR Push](../../Policy/ecr/ecr-push.md)
- [Trust Policy CodeBuild](../../Policy/vertrauen/trust-codebuild.md)
- [iam:PassRole](../../Policy/iam/iam-passrole.md)
