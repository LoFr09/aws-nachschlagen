[Startseite](../../README.md) · [CodeBuild](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# buildspec.yml für Docker-Build mit Push nach ECR (und imagedefinitions.json für ECS)

**Dienst:** CodeBuild · **Stichwörter:** codebuild, buildspec, buildspec.yml, docker build, docker push, ecr login, pre_build, build, post_build, artifacts, imagedefinitions.json, image tag, phasen, yaml

## Ziel

Eine `buildspec.yml`, mit der CodeBuild sich bei ECR anmeldet, das Image baut, mit einem eindeutigen Tag nach `webshop` pusht und für eine Pipeline die Datei `imagedefinitions.json` schreibt.

## Voraussetzungen

- Repository `webshop` in ECR, siehe [../ecr/repository-anlegen-image-pushen.md](../ecr/repository-anlegen-image-pushen.md).
- Die `buildspec.yml` liegt im **Wurzelordner** der Quelle, neben dem `Dockerfile`. Im ZIP direkt die Dateien, keinen übergeordneten Ordner.

## Schritte in der Konsole

Die Datei schreibst du lokal. In der CodeBuild-Konsole wählst du beim Projekt unter Buildspec **Use a buildspec file**. Dann sucht CodeBuild `buildspec.yml` im Wurzelordner der Quelle.

## Schritte mit der CLI

Variante 1, nur Image bauen und pushen:

```yaml
version: 0.2

env:
  variables:
    AWS_ACCOUNT_ID: "111122223333"
    IMAGE_REPO_NAME: "webshop"

phases:
  pre_build:
    commands:
      - echo Anmelden bei ECR
      - REPO_URI=$AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com/$IMAGE_REPO_NAME
      - aws ecr get-login-password --region $AWS_DEFAULT_REGION | docker login --username AWS --password-stdin $AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com
      - IMAGE_TAG=build-$CODEBUILD_BUILD_NUMBER
  build:
    commands:
      - echo Build gestartet
      - docker build -t $REPO_URI:$IMAGE_TAG .
  post_build:
    commands:
      - echo Push nach ECR
      - docker push $REPO_URI:$IMAGE_TAG
```

Variante 2, zusätzlich `imagedefinitions.json` für eine Pipeline mit ECS-Deploy (Container-Name `webshop` aus der Task Definition):

```yaml
version: 0.2

env:
  variables:
    AWS_ACCOUNT_ID: "111122223333"
    IMAGE_REPO_NAME: "webshop"
    CONTAINER_NAME: "webshop"

phases:
  pre_build:
    commands:
      - REPO_URI=$AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com/$IMAGE_REPO_NAME
      - aws ecr get-login-password --region $AWS_DEFAULT_REGION | docker login --username AWS --password-stdin $AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com
      - IMAGE_TAG=build-$CODEBUILD_BUILD_NUMBER
  build:
    commands:
      - docker build -t $REPO_URI:$IMAGE_TAG .
  post_build:
    commands:
      - docker push $REPO_URI:$IMAGE_TAG
      - printf '[{"name":"%s","imageUri":"%s"}]' $CONTAINER_NAME $REPO_URI:$IMAGE_TAG > imagedefinitions.json
      - cat imagedefinitions.json

artifacts:
  files:
    - imagedefinitions.json
```

Erklärung:

- `AWS_DEFAULT_REGION` und `CODEBUILD_BUILD_NUMBER` setzt CodeBuild selbst. Die Build-Nummer zählt pro Projekt hoch, das Tag ist also bei jedem Build neu. Das passt zu Tag immutability.
- Variablen aus einer Phase gelten in den späteren Phasen weiter (buildspec-Version 0.2 benutzt eine Shell für alle Befehle).
- `imagedefinitions.json` ist eine Liste mit `name` (Container-Name in der Task Definition) und `imageUri`.

YAML vor dem Hochladen prüfen:

```bash
python3 -c "import yaml,sys; yaml.safe_load(open('buildspec.yml')); print('YAML ok')"
```

## Prüfen, ob es geht

Im Build-Log stehen nacheinander die Phasen `PRE_BUILD`, `BUILD`, `POST_BUILD` mit `SUCCEEDED`. Danach:

```bash
aws ecr describe-images --repository-name webshop \
  --query 'sort_by(imageDetails,&imagePushedAt)[-1].imageTags'
```

Erwartet: das neueste Image hat das Tag `build-<Nummer>`.

## Typische Fehler

- Build scheitert sofort mit YAML-Fehler → Einrückung falsch, Tabs statt Leerzeichen, oder ein Befehl mit `: ` (Doppelpunkt und Leerzeichen) ohne Anführungszeichen → Befehl in `"..."` setzen, mit Python prüfen.
- Build scheitert beim ersten `docker`-Befehl mit einem Fehler zum Docker-Daemon → Privileged mode im Projekt aus → einschalten, siehe [projekt-docker-image-nach-ecr.md](projekt-docker-image-nach-ecr.md).
- Login klappt nicht, `AccessDenied` bei `GetAuthorizationToken` → Service Role ohne ECR-Rechte → Rechte ergänzen.
- Push scheitert, Tag existiert schon → festes Tag wie `v2` in der buildspec und Repository IMMUTABLE → Tag aus der Build-Nummer bilden.
- buildspec wird nicht gefunden → Datei liegt nicht im Wurzelordner des ZIP oder heisst anders (`buildspec.yaml`) → genau `buildspec.yml` im Wurzelordner.
- Pipeline-Deploy findet `imagedefinitions.json` nicht → `artifacts: files:` fehlt → Abschnitt ergänzen.
- Deploy tauscht das Image nicht → `name` in `imagedefinitions.json` passt nicht zum Container-Namen der Task Definition → gleichen Namen nehmen.

## Aufräumen

Nichts. Die Datei selbst kostet nichts. Die gepushten Images räumt eine Lifecycle Policy auf, siehe [../ecr/lifecycle-policy-setzen.md](../ecr/lifecycle-policy-setzen.md).

## Passende Policys

- [CodeBuild Grundrechte](../../Policy/codebuild/codebuild-grundrechte.md)
- [ECR Push](../../Policy/ecr/ecr-push.md)
