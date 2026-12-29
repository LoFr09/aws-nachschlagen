[Startseite](../../README.md) · [CodeBuild](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# buildspec.yml für Docker-Build mit Push nach ECR (und imagedefinitions.json für ECS)

**Dienst:** CodeBuild · **Stichwörter:** codebuild, buildspec, buildspec.yml, docker build, docker push, ecr login, pre_build, build, post_build, artifacts, imagedefinitions.json, image tag, phasen, yaml

## Ziel
Die `buildspec.yml` ist die Einkaufsliste für CodeBuild (Dienst, der Code baut). Sie sagt: bei ECR (Lager für Images) anmelden, Docker-Image bauen, hochladen.

## Voraussetzungen
[Repository `webshop` in ECR](../ecr/repository-anlegen-image-pushen.md).

## Schritte in der Konsole
1. Datei `buildspec.yml` mit dem Text unten erstellen. Kontonummer und Namen anpassen.
2. Neben das `Dockerfile` legen, ganz oben in der Quelle, in keinen Unterordner.
3. CodeBuild → Projekt → Buildspec → **Use a buildspec file**.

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
      - REGISTRY=$AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com
      - IMAGE=$REGISTRY/$IMAGE_REPO_NAME:build-$CODEBUILD_BUILD_NUMBER
      - aws ecr get-login-password --region $AWS_DEFAULT_REGION | docker login --username AWS --password-stdin $REGISTRY
  build:
    commands:
      - docker build -t $IMAGE .
  post_build:
    commands:
      - docker push $IMAGE
      # Ab hier nur für eine Pipeline mit ECS, sonst weglassen
      - printf '[{"name":"%s","imageUri":"%s"}]' $CONTAINER_NAME $IMAGE > imagedefinitions.json
artifacts:
  files:
    - imagedefinitions.json
```

Region und Build-Nummer setzt CodeBuild selbst.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| anderes Repository | `IMAGE_REPO_NAME` |
| Tests vor dem Bauen | Befehl unter `build` vor `docker build` |
| ECS-Container heisst anders | `CONTAINER_NAME`, genau wie in der Task Definition |

## Prüfen
ECR → `webshop`: Das neueste Image heisst `build-` und eine Nummer.

## Typische Fehler
- YAML-Fehler → nur Leerzeichen, keine Tabs. Einrückung wie oben.
- Fehler zum Docker-Daemon → **Privileged** im Projekt einschalten.
- `AccessDenied` → der Rolle fehlen [ECR-Rechte](../../Policy/ecr/ecr-push.md).
- Datei nicht gefunden → sie heisst nicht genau `buildspec.yml` oder liegt in einem Unterordner.

## Aufräumen
Alte Images in ECR löschen, sie kosten Speicher: [Lifecycle Policy](../ecr/lifecycle-policy-setzen.md).

## Mehr dazu
[CodeBuild-Projekt anlegen](projekt-docker-image-nach-ecr.md) · [Policy: CodeBuild](../../Policy/codebuild/codebuild-grundrechte.md)
