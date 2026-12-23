[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Image-Tags unveränderlich machen (Tag Immutability)

**Dienst:** ECR · **Stichwörter:** ecr, tag immutability, immutable, mutable, tags überschreiben verhindern, ImageTagAlreadyExistsException, put-image-tag-mutability, IMMUTABLE_WITH_EXCLUSION, latest

## Ziel
Im Repository `webshop` lässt sich ein Tag nur einmal pushen. Ausnahme: `latest` darf überschrieben werden.

## Voraussetzungen
Repository `webshop`: [Repository anlegen, Image pushen](repository-anlegen-image-pushen.md).

## Schritte in der Konsole
1. ECR → **Private registry** → **Repositories**.
2. `webshop` markieren → **Actions** → unter **Edit** **Repository** wählen.
3. **Image tag immutability** → **Immutable**.
4. Ausnahme gewünscht: bei **Immutable tag exclusion** `latest` eintragen.
5. **Save**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1

# Variante A: alle Tags unveränderlich
aws ecr put-image-tag-mutability --repository-name webshop \
  --image-tag-mutability IMMUTABLE

# Variante B: alle ausser latest
aws ecr put-image-tag-mutability --repository-name webshop \
  --image-tag-mutability IMMUTABLE_WITH_EXCLUSION \
  --image-tag-mutability-exclusion-filters filterType=WILDCARD,filter=latest
```
Für ein neues Repository gelten dieselben Optionen bei `aws ecr create-repository`.

## Prüfen, ob es geht
```bash
aws ecr describe-repositories --repository-names webshop \
  --query 'repositories[0].{Modus:imageTagMutability,Ausnahmen:imageTagMutabilityExclusionFilters}'
```
Erwartet: `IMMUTABLE` oder `IMMUTABLE_WITH_EXCLUSION` mit `latest`.

Gegenprobe mit einem geänderten Image und dem Tag `v1`, das es schon gibt:
```bash
KONTO=$(aws sts get-caller-identity --query Account --output text)
REG=$KONTO.dkr.ecr.$AWS_REGION.amazonaws.com
aws ecr get-login-password | docker login --username AWS --password-stdin $REG
printf 'FROM public.ecr.aws/docker/library/alpine:latest\nRUN date > /test\n' \
  | docker build --provenance=false -t $REG/webshop:v1 -
docker push $REG/webshop:v1
```
Erwartet: Der Push wird abgelehnt, weil das Tag schon existiert und unveränderlich ist.

## Typische Fehler
- `ImageTagAlreadyExistsException` → neues Tag nehmen (`v2`).
- Pipeline scheitert ab dem zweiten Lauf, weil sie `latest` pusht → Variante B oder Commit-Hash als Tag.

## Aufräumen
```bash
aws ecr put-image-tag-mutability --repository-name webshop --image-tag-mutability MUTABLE
```

## Mehr dazu
- [AWS: Tag Immutability](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-tag-mutability.html)
- [Image per Digest verwenden](image-per-digest-verwenden.md)
