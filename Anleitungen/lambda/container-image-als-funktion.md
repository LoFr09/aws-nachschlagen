[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda-Funktion aus einem Container-Image

**Dienst:** Lambda, ECR · **Stichwörter:** lambda, container image, docker, ecr, package-type image, ImageUri, dockerfile, public.ecr.aws/lambda/python, provenance, InvalidParameterValueException, image manifest not supported

## Ziel
Die Funktion `image-funktion` läuft aus einem eigenen Image in ECR.

## Voraussetzungen
Docker mit buildx auf dem Rechner. ECR-Repository und Funktion liegen in derselben Region.

## Schritte in der Konsole
1. Ordner mit `lambda_function.py` und `Dockerfile` anlegen (CLI-Schritt 1).
2. ECR → **Create repository** → Name `image-funktion` → **Create**.
3. Repository öffnen → **View push commands** → Befehle ausführen. Beim Build `--platform linux/amd64 --provenance=false` ergänzen.
4. Lambda → **Create function** → **Container image**.
5. Name `image-funktion` → **Browse images** → Image wählen.
6. Architecture **x86_64** → **Create function**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
REG=$KONTO.dkr.ecr.$AWS_REGION.amazonaws.com
NAME=image-funktion

# 1. Code und Dockerfile in einem eigenen Ordner
mkdir -p $NAME && cd $NAME
cat > lambda_function.py <<'EOF'
def handler(event, context):
    return {"nachricht": "Hallo aus dem Container", "event": event}
EOF
cat > Dockerfile <<'EOF'
FROM public.ecr.aws/lambda/python:3.14
COPY lambda_function.py ${LAMBDA_TASK_ROOT}
CMD [ "lambda_function.handler" ]
EOF

# 2. Repository anlegen, bauen, pushen
aws ecr create-repository --repository-name $NAME
aws ecr get-login-password | docker login --username AWS --password-stdin $REG
docker buildx build --platform linux/amd64 --provenance=false -t $REG/$NAME:v1 --load .
docker push $REG/$NAME:v1

# 3. Rolle mit Log-Rechten
cat > trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "lambda.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
ROLLE_ARN=$(aws iam create-role --role-name $NAME-rolle \
  --assume-role-policy-document file://trust.json --query Role.Arn --output text)
aws iam attach-role-policy --role-name $NAME-rolle \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
sleep 10

# 4. Funktion anlegen (kein Handler, keine Runtime: beides steckt im Image)
aws lambda create-function --function-name $NAME \
  --package-type Image --code ImageUri=$REG/$NAME:v1 \
  --architectures x86_64 --role $ROLLE_ARN
aws lambda wait function-active-v2 --function-name $NAME
```
Neues Image ausrollen (auch nötig, wenn das Tag gleich bleibt):
```bash
aws lambda update-function-code --function-name $NAME --image-uri $REG/$NAME:v1
aws lambda wait function-updated-v2 --function-name $NAME
```

## Prüfen, ob es geht
```bash
aws lambda invoke --function-name $NAME \
  --cli-binary-format raw-in-base64-out --payload '{"test": 1}' antwort.json
cat antwort.json
```
Erwartet: `StatusCode` 200, kein `FunctionError`, in der Datei `Hallo aus dem Container`.

## Typische Fehler
- Image wird beim Anlegen abgelehnt (Manifest nicht unterstützt) → mit `--provenance=false` und nur einer Plattform neu bauen und pushen.
- `exec format error` im Log → `linux/amd64` gehört zu `x86_64`, `linux/arm64` zu `arm64`.
- Lambda darf das Image nicht lesen → deinem Benutzer `ecr:GetRepositoryPolicy` und `ecr:SetRepositoryPolicy` geben, neu versuchen.
- Neuer Push, aber alter Code → `update-function-code` ausführen.
- Zip-Funktion lässt sich nicht auf Image umstellen → neue Funktion anlegen.

## Aufräumen
```bash
aws lambda delete-function --function-name $NAME
aws iam detach-role-policy --role-name $NAME-rolle \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam delete-role --role-name $NAME-rolle
aws ecr delete-repository --repository-name $NAME --force
aws logs delete-log-group --log-group-name /aws/lambda/$NAME
```

## Mehr dazu
- [AWS: Python-Funktion als Container-Image](https://docs.aws.amazon.com/lambda/latest/dg/python-image.html)
- [AWS: Anforderungen an das Image](https://docs.aws.amazon.com/lambda/latest/dg/images-create.html)
- [Repository anlegen, Image pushen](../ecr/repository-anlegen-image-pushen.md)
