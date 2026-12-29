[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# OIDC-Rolle für GitHub Actions

**Dienst:** IAM, STS, GitHub Actions · **Stichwörter:** oidc, github actions, openid connect, identity provider, AssumeRoleWithWebIdentity, token.actions.githubusercontent.com, ohne access key, id-token write, sub claim, immutable subject, deployment

## Ziel
GitHub lädt Dateien in deinen Bucket, ohne gespeicherten Schlüssel. AWS vertraut dem Ausweis (Token), den GitHub mitschickt. Das heisst OIDC.

## Voraussetzungen
GitHub-Repo `beispiel-org/web-app` und Bucket `web-deploy-bucket`.

## Schritte in der Konsole
1. IAM → **Identity providers** → **Add provider** → **OpenID Connect**.
2. Provider URL `https://token.actions.githubusercontent.com`, Audience `sts.amazonaws.com` → **Add provider**.
3. **Roles** → **Create role** → **Web identity** → Provider und Audience wählen.
4. Organization, Repository und Branch `main` eintragen → **Next** → **Next**.
5. Name `github-deploy-rolle` → **Create role**.
6. Rolle öffnen → **Add permissions** → **Create inline policy** → **JSON**, Policy unten → **Next** → Name `s3-deploy` → **Create policy**.
7. Repo nach dem 15. Juli 2026 erstellt, umbenannt oder verschoben? **Trust relationships** → **Edit trust policy** → bei `sub` die Form mit Nummern eintragen → **Update policy**:
   `repo:beispiel-org@123456/web-app@456789:ref:refs/heads/main`
   Die Nummern (`owner.id` und `id`) zeigt `https://api.github.com/repos/beispiel-org/web-app` im Browser.
8. Im Repo die Datei `.github/workflows/deploy.yml` anlegen.

```json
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
```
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
      - run: aws s3 sync . s3://web-deploy-bucket --delete --exclude ".git*"
```
`--delete` löscht im Bucket alles, was nicht im Repo ist.

## Prüfen
Auf `main` pushen → GitHub → **Actions**: Der Lauf ist grün, die Dateien liegen im Bucket.

## Typische Fehler
- `Not authorized to perform sts:AssumeRoleWithWebIdentity` → `sub` passt nicht: Branch, Schreibweise oder Schritt 7.
- Workflow benutzt `environment:` → `sub` endet auf `:environment:NAME`.
- `Credentials could not be loaded` → `id-token: write` fehlt.
- Provider gibt es schon → weiter mit Schritt 3.

## Aufräumen
Workflow, dann Rolle löschen. Provider nur, wenn ihn niemand sonst braucht.

## Mehr dazu
[IAM einfach erklärt](einfach-erklaert.md) · [AWS: OIDC](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html) · [GitHub: OIDC](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)
