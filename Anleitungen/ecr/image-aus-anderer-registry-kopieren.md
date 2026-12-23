[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Image aus Docker Hub oder anderer Registry nach ECR kopieren

**Dienst:** ECR · **Stichwörter:** ecr, image kopieren, docker hub, public ecr, docker tag, docker push, imagetools create, crane, toomanyrequests, rate limit, exec format error, mirror

## Ziel
`nginx:alpine` liegt im eigenen Repository `nginx-kopie`. Tasks ohne Internet können es von dort ziehen.

## Voraussetzungen
Docker mit buildx und Internet auf dem Rechner.

## Schritte in der Konsole
1. ECR → **Create repository** → Name `nginx-kopie` → **Create**.
2. Repository öffnen → **View push commands** → Anmeldebefehl ausführen.
3. Das Kopieren selbst geht nur mit Docker, siehe CLI.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
REG=$KONTO.dkr.ecr.$AWS_REGION.amazonaws.com
QUELLE=public.ecr.aws/docker/library/nginx:alpine

# 1. Repository und Anmeldung
aws ecr create-repository --repository-name nginx-kopie
aws ecr get-login-password | docker login --username AWS --password-stdin $REG
```
Variante A, eine Architektur (für Fargate x86 und Lambda):
```bash
docker pull --platform linux/amd64 $QUELLE
docker tag $QUELLE $REG/nginx-kopie:alpine
docker push $REG/nginx-kopie:alpine
```
Variante B, alle Architekturen, ohne lokalen Download:
```bash
docker buildx imagetools create -t $REG/nginx-kopie:alpine $QUELLE
```
Private Quelle: vorher mit `docker login` auch dort anmelden.

## Prüfen, ob es geht
```bash
aws ecr describe-images --repository-name nginx-kopie --image-ids imageTag=alpine \
  --query 'imageDetails[0].[imageTags,imagePushedAt]'
docker buildx imagetools inspect $REG/nginx-kopie:alpine
```
Erwartet: Tag `alpine` mit aktuellem Datum. Bei Variante B listet `inspect` mehrere Plattformen.

## Typische Fehler
- `toomanyrequests` → `public.ecr.aws/docker/library/…` als Quelle nehmen oder bei Docker Hub anmelden.
- `name unknown` → ECR-Repository anlegen (Schritt 1).
- `no basic auth credentials` → bei ECR neu anmelden, Region prüfen.
- `exec format error` im Task → `--platform` passend wählen oder Variante B.

## Aufräumen
```bash
aws ecr delete-repository --repository-name nginx-kopie --force
docker rmi $REG/nginx-kopie:alpine $QUELLE
```
Bei Variante B liegt lokal nichts, `docker rmi` entfällt.

## Mehr dazu
- [AWS: Image pushen](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-ecr-image.html)
- [Docker: imagetools create](https://docs.docker.com/reference/cli/docker/buildx/imagetools/create/)
- [Task im privaten Subnetz](../ecs/task-im-privaten-subnetz-mit-endpoints.md)
