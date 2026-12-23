[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Fehlersuche: docker push oder pull mit ECR geht nicht

**Dienst:** ECR · **Stichwörter:** ecr, no basic auth credentials, 403 forbidden, denied, name unknown, repository does not exist, not found, pull access denied, token expired, timeout, CannotPullContainerError, ImageTagAlreadyExistsException, exec format error

## Ziel
Du findest in wenigen Minuten, warum Push oder Pull scheitert.

## Voraussetzungen
AWS CLI und Docker auf dem Rechner, auf dem der Fehler auftritt.

## Der Reihe nach prüfen

| Meldung | Schritt |
|---|---|
| `no basic auth credentials`, Token abgelaufen | 1 |
| Repository existiert nicht, `name unknown` | 2 |
| `not found`, Tag fehlt | 3 |
| `403 Forbidden`, `denied`, `not authorized` | 4 |
| Timeout, hängt | 5 |
| Tag existiert schon, unveränderlich | 6 |
| `exec format error` | 7 |

**1. Neu anmelden, richtige Region**
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
REG=$KONTO.dkr.ecr.$AWS_REGION.amazonaws.com
aws ecr get-login-password | docker login --username AWS --password-stdin $REG
```
Erwartet: `Login Succeeded`. Die Anmeldung gilt 12 Stunden und nur für diese Region. Bei `sudo docker push` auch `sudo docker login` verwenden.

**2. Gibt es das Repository?**
```bash
aws ecr describe-repositories --query 'repositories[].repositoryUri' --output table
```
Fehlt es: `aws ecr create-repository --repository-name webshop`. Die URI muss genau so im `docker tag` stehen.

**3. Gibt es das Tag?**
```bash
aws ecr list-images --repository-name webshop --query 'imageIds[].imageTag'
```
Fehlt es: pushen oder das richtige Tag verwenden. Ohne Angabe sucht Docker `latest`.

**4. Rechte**
```bash
aws sts get-caller-identity --query Arn
aws ecr get-repository-policy --repository-name webshop --query policyText --output text
```
Diese IAM Policy reicht für Push und Pull:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "ecr:GetAuthorizationToken", "Resource": "*" },
    {
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage",
        "ecr:InitiateLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:CompleteLayerUpload",
        "ecr:PutImage"
      ],
      "Resource": "arn:aws:ecr:eu-central-1:111122223333:repository/webshop"
    }
  ]
}
```
`RepositoryPolicyNotFoundException` ist im eigenen Konto in Ordnung. Ein `Deny` in der Repository Policy sperrt trotz IAM-Recht. Anderes Konto: [Repository Policy](repository-policy-fuer-anderes-konto.md).

**5. Netz**
```bash
curl -sI --max-time 5 https://$REG/v2/ | head -1
```
Erwartet: `401`. Das heisst, ECR ist erreichbar. Kommt nichts: Internet, NAT oder [VPC Endpoints](zugriff-ueber-vpc-endpoints.md) prüfen. Startet der Pull und hängt bei den Layern: Zugang zu S3 fehlt.

**6. Tag unveränderlich**
```bash
aws ecr describe-repositories --repository-names webshop --query 'repositories[0].imageTagMutability'
```
Bei `IMMUTABLE` ein neues Tag pushen: [Tag Immutability](image-tags-unveraenderlich.md).

**7. Architektur**
```bash
docker image inspect $REG/webshop:v1 --format '{{.Os}}/{{.Architecture}}'
```
Muss zum Ziel passen. Sonst neu bauen mit `docker buildx build --platform linux/amd64`.

## Prüfen, ob es geht
```bash
docker pull $REG/webshop:v1
```
Erwartet: `Downloaded newer image` oder `Image is up to date`.

## Typische Fehler
- Lokal geht es, ECS nicht → Execution Role und Netz des Tasks prüfen: [Tasks stoppen sofort](../ecs/fehlersuche-tasks-stoppen-sofort.md).
- `Filesystem verification failed` → Platz prüfen mit `df -h`, dann nochmals ziehen.
- Anmeldung klappt, Push `403` → Konto und Region in der URI mit Schritt 2 vergleichen.
- Archiviertes Image lässt sich nicht ziehen → zuerst in ECR wiederherstellen.

## Aufräumen
Nichts, es wurde nur gelesen.

## Mehr dazu
- [AWS: Fehler bei Docker-Befehlen](https://docs.aws.amazon.com/AmazonECR/latest/userguide/common-errors-docker.html)
- [AWS: Rechte für den Push](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-push-iam.html)
- [Policy: ECR Push](../../Policy/ecr/ecr-push.md)
