[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Image aus Docker Hub oder anderer Registry nach ECR kopieren

**Dienst:** ECR · **Stichwörter:** ecr, image kopieren, docker hub, public ecr, docker tag, docker push, imagetools create, crane, toomanyrequests, rate limit, exec format error, mirror

## Ziel
Ein fremdes Image, hier `nginx:alpine`, liegt danach in deinem eigenen ECR. Tasks ohne Internet können es von dort holen.

## Voraussetzungen
Docker und Internet. Ohne Docker auf dem PC: CloudShell (Terminal in der Konsole).

## Schritte in der Konsole
1. ECR → **Create repository** → Name `nginx-kopie` → **Create**.
2. Repository öffnen → **View push commands** → ersten Befehl (Anmelden) im Terminal ausführen.
3. Kopieren geht nur mit Docker. Mit deiner Kontonummer:

```bash
docker pull --platform linux/amd64 public.ecr.aws/docker/library/nginx:alpine
docker tag public.ecr.aws/docker/library/nginx:alpine \
  111122223333.dkr.ecr.eu-central-1.amazonaws.com/nginx-kopie:alpine
docker push 111122223333.dkr.ecr.eu-central-1.amazonaws.com/nginx-kopie:alpine
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| ARM / Graviton | `--platform linux/arm64` |
| Alle CPU-Arten | Befehl unten, braucht buildx |
| Image von Docker Hub | Quelle zum Beispiel `traefik/whoami:latest` |
| Private Quelle | vorher auch dort mit `docker login` anmelden |
| Automatisch nachladen | [Pull-Through-Cache](aufgaben/docker-hub-pull-through-cache.md) |

```bash
docker buildx imagetools create \
  -t 111122223333.dkr.ecr.eu-central-1.amazonaws.com/nginx-kopie:alpine \
  public.ecr.aws/docker/library/nginx:alpine
```

## Prüfen
ECR → `nginx-kopie`: Tag `alpine` mit heutigem Datum.

## Typische Fehler
- `toomanyrequests` → Docker Hub bremst. Quelle `public.ecr.aws/docker/library/…` nehmen oder dort anmelden.
- `name unknown` → Schritt 1 fehlt.
- `no basic auth credentials` → Schritt 2 wiederholen, Region prüfen.
- `exec format error` im Task → falsche `--platform`.

## Aufräumen
`nginx-kopie` auswählen → **Delete**. Gespeicherte Images kosten.

## Mehr dazu
[ECR einfach erklärt](einfach-erklaert.md) · [Task ohne Internet](../ecs/task-im-privaten-subnetz-mit-endpoints.md) · [AWS: Image pushen](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-ecr-image.html) · [Docker: imagetools](https://docs.docker.com/reference/cli/docker/buildx/imagetools/create/)
