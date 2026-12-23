[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# OIDC-Rolle für GitHub Actions

**Dienst:** IAM, STS, GitHub Actions · **Stichwörter:** oidc, github actions, openid connect, identity provider, AssumeRoleWithWebIdentity, token.actions.githubusercontent.com, ohne access key, id-token write, sub claim, immutable subject, deployment

## Ziel
Ein GitHub-Workflow lädt Dateien in den Bucket `web-deploy-bucket`, ohne gespeicherte Access Keys.

## Voraussetzungen
- GitHub-Repo, hier `beispiel-org/web-app`, Branch `main`.
- Bucket `web-deploy-bucket` existiert.
- **Wichtig:** Das Feld `sub` im Token muss genau zur Trust Policy passen:

| Repo | `sub` |
|---|---|
| nach dem 15. Juli 2026 erstellt, umbenannt oder verschoben | `repo:beispiel-org@123456/web-app@456789:ref:refs/heads/main` |
| älter | `repo:beispiel-org/web-app:ref:refs/heads/main` |

## Schritte in der Konsole
1. IAM → **Identity providers** → **Add provider** → **OpenID Connect**.
2. Provider URL `https://token.actions.githubusercontent.com`, Audience `sts.amazonaws.com` → **Add provider**.
3. **Roles** → **Create role** → **Web identity** → Provider wählen, Audience `sts.amazonaws.com`.
4. Organization, Repository und Branch eintragen → **Next** → **Next** → Name `github-deploy-rolle` → **Create role**.
5. Rolle öffnen → **Add permissions** → **Create inline policy** → **JSON** → `deploy.json` aus Schritt 3 der CLI → **Next** → Name `s3-deploy` → **Create policy**.
6. Bei neuem Repo: Tab **Trust relationships** → **Edit trust policy** → `sub` auf die Form mit IDs ändern → **Update policy**.

## Schritte mit der CLI
```bash
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. Provider, einmal pro Konto. Vorher nachsehen, ob es ihn schon gibt
aws iam list-open-id-connect-providers
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com

# 2. IDs für ein neues Repo holen (öffentliches Repo; privat: gh api repos/beispiel-org/web-app)
curl -s https://api.github.com/repos/beispiel-org/web-app \
  | python3 -c 'import json,sys; r=json.load(sys.stdin); print(r["owner"]["id"], r["id"])'
# Neues Repo, mit deinen IDs: SUB="repo:beispiel-org@123456/web-app@456789:ref:refs/heads/main"
SUB="repo:beispiel-org/web-app:ref:refs/heads/main"

# 3. Trust Policy und Rechte
cat > trust.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::$KONTO:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "$SUB"
        }
      }
    }
  ]
}
EOF
cat > deploy.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "s3:ListBucket", "Resource": "arn:aws:s3:::web-deploy-bucket" },
    {
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::web-deploy-bucket/*"
    }
  ]
}
EOF
aws iam create-role --role-name github-deploy-rolle \
  --assume-role-policy-document file://trust.json
aws iam put-role-policy --role-name github-deploy-rolle \
  --policy-name s3-deploy --policy-document file://deploy.json
```
Workflow `.github/workflows/deploy.yml`:
```yaml
name: deploy
on:
  push:
    branches: [main]
permissions:
  id-token: write
  contents: read
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: arn:aws:iam::111122223333:role/github-deploy-rolle
          aws-region: eu-central-1
      - run: aws sts get-caller-identity --query Arn --output text
      - run: aws s3 sync . s3://web-deploy-bucket --delete --exclude ".git*"
```

## Prüfen, ob es geht
Auf `main` pushen → GitHub → **Actions** → Lauf öffnen. Erwartet: `assumed-role/github-deploy-rolle/…` und grüner Lauf.
```bash
aws s3 ls s3://web-deploy-bucket
```

## Typische Fehler
- `Not authorized to perform sts:AssumeRoleWithWebIdentity` → `sub` passt nicht: falscher Branch, Schreibweise oder Form mit IDs nötig.
- Workflow benutzt `environment:` → `sub` endet dann auf `:environment:NAME` statt `:ref:…`.
- `Credentials could not be loaded` → `id-token: write` fehlt im Workflow.
- `EntityAlreadyExists` beim Provider → gibt es schon → weiter mit Schritt 2.
- Jeder Branch soll dürfen → `sub` unter `StringLike` mit `:*` statt `:ref:refs/heads/main` am Ende. Nie nur `*`.

## Aufräumen
```bash
aws iam delete-role-policy --role-name github-deploy-rolle --policy-name s3-deploy
aws iam delete-role --role-name github-deploy-rolle
# Provider nur löschen, wenn ihn keine andere Rolle braucht
aws iam delete-open-id-connect-provider \
  --open-id-connect-provider-arn arn:aws:iam::$KONTO:oidc-provider/token.actions.githubusercontent.com
rm trust.json deploy.json
```
Den Workflow im Repo löschen.

## Mehr dazu
- [AWS: Rolle für OIDC, Abschnitt GitHub](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html)
- [GitHub: OIDC mit AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)
- [S3: Ordner synchronisieren](../s3/ordner-synchronisieren-mit-cli.md)
