[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Repository mit Scan on push anlegen und Image bauen, taggen, pushen

**Dienst:** ECR · **Stichwörter:** ecr, repository, docker push, image hochladen, tag, scan on push, tag immutability, get-login-password, docker login, registry, dockerfile, build

## Ziel

Ein privates ECR-Repository `webshop` mit Scan on push. Darin liegt ein selbst gebautes Image mit dem Tag `v1`.

## Voraussetzungen

- Docker oder Podman auf dem Rechner, auf dem gebaut wird. Mit Podman `podman` statt `docker` schreiben. Achtung: `podman build` kennt `--provenance` nicht. Dort stattdessen `podman build --platform linux/amd64 --format docker -t webshop:v1 .`
- Ein Ordner, in dem `Dockerfile` **und** alle Dateien liegen, die das Dockerfile kopiert. Beispiel:

```dockerfile
FROM public.ecr.aws/docker/library/nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

## Schritte in der Konsole

1. ECR-Konsole, **Private registry**, **Repositories**, **Create repository**.
2. Repository name: `webshop`.
3. Tag immutability: einschalten, wenn die Aufgabe es verlangt. Dann lässt sich jedes Tag nur einmal pushen.
4. Scan on push einschalten (bei den Image-Scan-Einstellungen).
5. **Create**.
6. Repository öffnen, **View push commands**. Dort stehen die vier Befehle (Login, Build, Tag, Push) fertig mit deiner Konto-ID und Region. Sie im Terminal ausführen, das Tag aber auf `v1` ändern.

## Schritte mit der CLI

```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
REG=$KONTO.dkr.ecr.eu-central-1.amazonaws.com

# 1. Repository anlegen (muss VOR dem Push existieren, ECR legt es nicht selbst an)
aws ecr create-repository --repository-name webshop \
  --image-scanning-configuration scanOnPush=true \
  --image-tag-mutability IMMUTABLE

# 2. Im Ordner mit Dockerfile bauen. Der Punkt am Ende ist der Build-Kontext (dieser Ordner).
#    --platform linux/amd64: Fargate läuft standardmässig auf X86_64, ein arm64-Image (Mac) stürzt dort ab.
#    --provenance=false: nur ein einzelnes Image, kein zusätzlicher Attestierungs-Eintrag im Repository.
docker build --platform linux/amd64 --provenance=false -t webshop:v1 .

# 3. Zweiten Namen vergeben. Der Name bestimmt, wohin gepusht wird: Registry/Repository:Tag
docker tag webshop:v1 $REG/webshop:v1

# 4. Bei ECR anmelden. Benutzername ist immer AWS, das Passwort kommt über die Pipe.
aws ecr get-login-password --region eu-central-1 | docker login --username AWS --password-stdin $REG

# 5. Pushen
docker push $REG/webshop:v1
```

## Prüfen, ob es geht

```bash
aws ecr describe-images --repository-name webshop \
  --query 'imageDetails[].{Tags:imageTags,Gepusht:imagePushedAt}' --output table

aws ecr describe-repositories --repository-names webshop \
  --query 'repositories[0].{Scan:imageScanningConfiguration.scanOnPush,Tags:imageTagMutability,URI:repositoryUri}'
```

Erwartet: ein Image mit Tag `v1`, `Scan` = `true`, `Tags` = `IMMUTABLE`. In der Konsole steht das Image im Repository mit Tag `v1`.

## Typische Fehler

- `failed to read dockerfile` oder `no such file` beim Build → Dockerfile oder kopierte Datei liegt nicht im übergebenen Ordner → `cd` in den Ordner, Punkt am Ende nicht vergessen.
- `permission denied` auf `/var/run/docker.sock` → Benutzer nicht in der Gruppe `docker` → `sudo usermod -aG docker $USER`, dann `newgrp docker`. Nicht mit `sudo docker` umgehen: dann läuft der Login als dein Benutzer, Build und Push aber als root, und der Push scheitert.
- Push meldet, das Repository existiert nicht → Repository vorher anlegen, Name und Region prüfen.
- Push mit Tag, das es schon gibt, wird abgelehnt → Tag immutability ist an → neues Tag nehmen (`v2`), `latest` nicht zweimal pushen.
- Task auf Fargate stürzt mit `exec format error` ab → Image für arm64 gebaut → mit `--platform linux/amd64` neu bauen.
- Login abgelaufen → Das Token von `get-login-password` gilt nur begrenzt → Login-Befehl erneut ausführen.

## Aufräumen

1. `aws ecr delete-repository --repository-name webshop --force` (löscht das Repository samt Images).

## Passende Policys

- [ECR Push](../../Policy/ecr/ecr-push.md)
- [ECR Pull](../../Policy/ecr/ecr-pull.md)
- [Repository Policy für anderes Konto](../../Policy/ecr/ecr-repository-policy-anderes-konto.md)
