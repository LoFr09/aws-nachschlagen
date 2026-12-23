[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Repository beim Push automatisch anlegen (Creation Template)

**Dienst:** ECR · **Stichwörter:** ecr, repository creation template, create on push, CREATE_ON_PUSH, repository automatisch anlegen, vorlage, name unknown, repository does not exist, prefix, ROOT

## Ziel
Ein Push nach `prod/irgendwas` legt das Repository selbst an, mit unveränderlichen Tags und Lifecycle Policy.

## Voraussetzungen
- Docker lokal.
- Das Template gilt nur für **neue** Repositories, bestehende bleiben unverändert.

## Schritte in der Konsole
1. ECR → **Private registry** → **Repository creation templates** → **Create template**.
2. **A specific prefix** → `prod` (gilt für alles unter `prod/`).
3. **Applied for** → `CREATE_ON_PUSH` → **Next**.
4. **Image tag mutability** → **Immutable**.
5. **Repository lifecycle policy** → JSON aus CLI-Schritt 1 → **Next**.
6. **Create**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
REG=$KONTO.dkr.ecr.$AWS_REGION.amazonaws.com

# 1. Lifecycle Policy: nur die letzten 10 Images behalten
cat > lifecycle.json <<'EOF'
{
  "rules": [
    {
      "rulePriority": 1,
      "description": "Nur 10 Images behalten",
      "selection": {
        "tagStatus": "any",
        "countType": "imageCountMoreThan",
        "countNumber": 10
      },
      "action": { "type": "expire" }
    }
  ]
}
EOF

# 2. Template anlegen
aws ecr create-repository-creation-template --prefix prod \
  --applied-for CREATE_ON_PUSH \
  --image-tag-mutability IMMUTABLE \
  --lifecycle-policy file://lifecycle.json

# 3. In ein Repository pushen, das es noch nicht gibt
aws ecr get-login-password | docker login --username AWS --password-stdin $REG
docker pull public.ecr.aws/docker/library/alpine:latest
docker tag public.ecr.aws/docker/library/alpine:latest $REG/prod/test-app:v1
docker push $REG/prod/test-app:v1
```
Für alle Repositories: `--prefix ROOT`. Auch für Replikation: `--applied-for CREATE_ON_PUSH REPLICATION`.

Mit Tags oder KMS im Template braucht es zusätzlich eine Rolle (`--custom-role-arn`), siehe AWS-Link unten.

## Prüfen, ob es geht
```bash
aws ecr describe-repositories --repository-names prod/test-app \
  --query 'repositories[0].[repositoryName,imageTagMutability]'
aws ecr get-lifecycle-policy --repository-name prod/test-app --query lifecyclePolicyText
```
Erwartet: `prod/test-app`, `IMMUTABLE` und die Lifecycle Policy.

## Typische Fehler
- Push meldet, dass das Repository nicht existiert → Name muss mit `prod/` beginnen und das Template `CREATE_ON_PUSH` enthalten.
- `AccessDenied` beim ersten Push → `ecr:CreateRepository` ergänzen.
- Einstellungen fehlen → Repository gab es schon vorher, von Hand setzen.
- `TemplateAlreadyExistsException` → `update-repository-creation-template` verwenden.

## Aufräumen
```bash
aws ecr delete-repository-creation-template --prefix prod
aws ecr delete-repository --repository-name prod/test-app --force
```

## Mehr dazu
- [AWS: Repository creation templates](https://docs.aws.amazon.com/AmazonECR/latest/userguide/repository-creation-templates.html)
- [AWS: Rolle für Templates](https://docs.aws.amazon.com/AmazonECR/latest/userguide/repository-creation-templates-create-iam.html)
- [Lifecycle Policy setzen](lifecycle-policy-setzen.md)
