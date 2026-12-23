[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Image per Digest statt per Tag verwenden

**Dienst:** ECR, ECS · **Stichwörter:** ecr, digest, sha256, image pinnen, tag kann sich ändern, imageDigest, docker pull digest, task definition, reproduzierbar

## Ziel
Der ECS-Service `webshop-api` benutzt genau ein bestimmtes Image, auch wenn jemand das Tag `v1` überschreibt.

## Voraussetzungen
- Repository `webshop` mit Image `v1`: [Repository anlegen, Image pushen](repository-anlegen-image-pushen.md).
- Für ECS: [Service hinter ALB](../ecs/service-hinter-alb-zwei-az.md) und `jq`.

## Schritte in der Konsole
1. ECR → **Repositories** → `webshop` → Tag `v1` anklicken.
2. **Digest** kopieren (`sha256:…`).
3. ECS → **Task definitions** → `webshop-api` → **Create new revision**.
4. Image URI: `:v1` durch `@sha256:…` ersetzen → **Create**.
5. Service `webshop-api` → **Update service** → neue Revision → **Update**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
REG=$KONTO.dkr.ecr.$AWS_REGION.amazonaws.com

# 1. Digest zum Tag holen
DIGEST=$(aws ecr describe-images --repository-name webshop --image-ids imageTag=v1 \
  --query 'imageDetails[0].imageDigest' --output text)
IMAGE=$REG/webshop@$DIGEST
echo $IMAGE

# 2. Lokal ziehen
aws ecr get-login-password | docker login --username AWS --password-stdin $REG
docker pull $IMAGE

# 3. In die Task Definition einsetzen und ausrollen
ALT=$(aws ecs describe-services --cluster webshop-cluster --services webshop-api \
  --query 'services[0].taskDefinition' --output text)
aws ecs describe-task-definition --task-definition $ALT --query taskDefinition \
  | jq --arg image "$IMAGE" '
      {family, taskRoleArn, executionRoleArn, networkMode, requiresCompatibilities,
       cpu, memory, runtimePlatform, volumes, containerDefinitions}
      | with_entries(select(.value != null))
      | .containerDefinitions[0].image = $image' > taskdef-digest.json
NEU=$(aws ecs register-task-definition --cli-input-json file://taskdef-digest.json \
  --query taskDefinition.taskDefinitionArn --output text)
aws ecs update-service --cluster webshop-cluster --service webshop-api --task-definition $NEU
aws ecs wait services-stable --cluster webshop-cluster --services webshop-api
```

## Prüfen, ob es geht
```bash
aws ecs describe-task-definition --task-definition $NEU \
  --query 'taskDefinition.containerDefinitions[0].image'
```
Erwartet: die URI endet mit `@sha256:…` und dem Digest aus Schritt 1.

## Typische Fehler
- `invalid reference format` → `@` statt `:` vor `sha256`: `webshop@sha256:…`.
- Image nicht gefunden → Region und Repository prüfen, Schritt 1 wiederholen.
- Neues Image wird nicht verwendet → neuen Digest eintragen, neue Revision ausrollen.
- Task startet später nicht mehr → Image wurde gelöscht, [Lifecycle Policy](lifecycle-policy-setzen.md) anpassen.

## Aufräumen
```bash
aws ecs update-service --cluster webshop-cluster --service webshop-api --task-definition $ALT
aws ecs wait services-stable --cluster webshop-cluster --services webshop-api
aws ecs deregister-task-definition --task-definition $NEU
docker rmi $IMAGE
```

## Mehr dazu
- [AWS: Image ziehen](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-pull-ecr-image.html)
- [Tags unveränderlich machen](image-tags-unveraenderlich.md)
