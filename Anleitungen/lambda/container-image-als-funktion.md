[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Lambda-Funktion aus einem Container-Image

**Dienst:** Lambda, ECR · **Stichwörter:** lambda, container image, docker, ecr, package-type image, ImageUri, dockerfile, public.ecr.aws/lambda/python, provenance, InvalidParameterValueException, image manifest not supported

## Ziel
Ein Image ist ein fertiges Paket mit Code und allem, was er braucht. Die Funktion `image-funktion` startet daraus.

## Voraussetzungen
Docker auf dem Rechner oder in der CloudShell (Terminal in der Konsole).

## Schritte in der Konsole
1. Leeren Ordner anlegen, darin die Datei `lambda_function.py`:

```python
def handler(event, context):
    return {"nachricht": "Hallo aus dem Container"}
```

2. Daneben die Datei `Dockerfile` (Bauplan):

```dockerfile
FROM public.ecr.aws/lambda/python:3.14
COPY lambda_function.py ${LAMBDA_TASK_ROOT}
CMD [ "lambda_function.handler" ]
```

3. ECR (Lager für Images) → **Create repository** → Name `image-funktion` → **Create**.
4. Repository öffnen → **View push commands**. Den ersten Befehl (Anmelden) ausführen.
5. Den Build-Befehl so ändern:

```bash
docker buildx build --platform linux/amd64 --provenance=false -t image-funktion --load .
```

6. Die restlichen zwei Befehle (Tag und Push) ausführen.
7. Lambda → **Create function** → **Container image**.
8. Name `image-funktion` → **Browse images** → Image wählen.
9. Architecture **x86_64** → **Create function**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| arm64 / Graviton | `linux/arm64` und Architecture **arm64** |
| Zugriff auf S3 oder Tabelle | [eigene Rolle](funktion-mit-eigener-rolle-erstellen.md) wählen |
| Neues Image ausrollen | nach dem Push den Befehl unten |

Laut AWS-Doku geht das Ausrollen per Befehl, auch bei gleichem Tag. In der CloudShell:

```bash
aws lambda update-function-code --function-name image-funktion \
  --image-uri 111122223333.dkr.ecr.eu-central-1.amazonaws.com/image-funktion:latest
```

## Prüfen
Tab **Test** → **Test**. Es erscheint `Hallo aus dem Container`.

## Typische Fehler
- Image abgelehnt → mit `--provenance=false` und nur einer Plattform neu bauen.
- `exec format error` → `amd64` gehört zu **x86_64**, `arm64` zu **arm64**.
- Lambda darf das Image nicht lesen → dein Benutzer braucht `ecr:GetRepositoryPolicy` und `ecr:SetRepositoryPolicy`.
- Alter Code läuft → nach dem Push auch ausrollen.

## Aufräumen
Funktion löschen, dann ECR-Repository, Rolle und Log Group.

## Mehr dazu
[Lambda einfach erklärt](einfach-erklaert.md) · [Image pushen](../ecr/repository-anlegen-image-pushen.md) · [AWS: Python als Image](https://docs.aws.amazon.com/lambda/latest/dg/python-image.html) · [AWS: Anforderungen](https://docs.aws.amazon.com/lambda/latest/dg/images-create.html)
