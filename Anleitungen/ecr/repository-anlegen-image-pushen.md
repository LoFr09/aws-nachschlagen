[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Repository mit Scan on push anlegen und Image bauen, taggen, pushen

**Dienst:** ECR · **Stichwörter:** ecr, repository, docker push, image hochladen, tag, scan on push, tag immutability, get-login-password, docker login, registry, dockerfile, build

## Ziel
Du packst eine Webseite in ein Image (Programm-Paket) und legst es in ECR ab.

## Voraussetzungen
Docker, sonst CloudShell (Terminal in der Konsole). In einem Ordner liegen `index.html` und die Datei `Dockerfile` (Bauplan):

```dockerfile
FROM public.ecr.aws/docker/library/nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

## Schritte in der Konsole
1. ECR → **Private registry** → **Repositories** → **Create repository**.
2. Name `webshop`.
3. Scan on push (Prüfung beim Hochladen) einschalten.
4. **Create**.
5. Repository öffnen → **View push commands**. Dort stehen vier fertige Befehle.
6. Im Terminal in den Ordner wechseln und Befehl 1 (Anmelden) ausführen.
7. Statt Befehl 2 diesen nehmen, samt Punkt am Ende:

```bash
docker build --platform linux/amd64 --provenance=false -t webshop:v1 .
```

8. Befehle 3 (Tag) und 4 (Push) ausführen, dabei überall `latest` durch `v1` ersetzen.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Tags nicht überschreibbar | beim Anlegen **Image tag immutability** → **Immutable** |
| Eigener Schlüssel | nur beim Anlegen: [KMS](verschluesselung-mit-kms.md) |
| ARM / Graviton | `--platform linux/arm64` |
| Podman statt Docker | `podman build --platform linux/amd64 --format docker -t webshop:v1 .` |

## Prüfen
Repository öffnen: Tag `v1` steht in der Liste.

## Typische Fehler
- `failed to read dockerfile` → im falschen Ordner, oder der Punkt fehlt.
- `permission denied … docker.sock` → `sudo usermod -aG docker $USER`, dann `newgrp docker`. Nicht mit `sudo` mischen.
- Tag gibt es schon → `v2` nehmen.
- `exec format error` beim Start → mit `--platform linux/amd64` neu bauen.

## Aufräumen
Repository auswählen → **Delete**, löscht alle Images darin. Gespeicherte Images kosten.

## Mehr dazu
[ECR einfach erklärt](einfach-erklaert.md) · [Fehlersuche](fehlersuche-push-und-pull.md) · [Policy: Push](../../Policy/ecr/ecr-push.md) · [AWS: Image pushen](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-ecr-image.html)
