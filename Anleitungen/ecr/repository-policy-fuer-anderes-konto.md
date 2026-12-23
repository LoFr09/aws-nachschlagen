[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Anderes Konto darf Images ziehen (Repository Policy)

**Dienst:** ECR, IAM · **Stichwörter:** ecr, repository policy, cross-account, anderes konto, set-repository-policy, pull access denied, 403 forbidden, not authorized to perform ecr:BatchGetImage

## Ziel
Konto `444455556666` darf Images aus dem Repository `webshop` in Konto `111122223333` ziehen.

## Voraussetzungen
- Repository `webshop` mit Image `v1` im Konto `111122223333`: [Repository anlegen, Image pushen](repository-anlegen-image-pushen.md).
- Zugriff auf beide Konten. Es braucht **beide** Policys: Repository Policy und IAM Policy.

## Schritte in der Konsole
Konto `111122223333`:
1. ECR → **Repositories** → `webshop` → links **Permissions** → **Edit**.
2. **Add statement** → Statement name `FremdesKontoPull`, Effect **Allow**.
3. **AWS Account IDs** `444455556666`.
4. **Actions**: `BatchCheckLayerAvailability`, `GetDownloadUrlForLayer`, `BatchGetImage` → **Save**.

Konto `444455556666`:

5. IAM → Rolle oder Benutzer öffnen → **Add permissions** → **Create inline policy** → **JSON**.
6. Policy aus CLI-Schritt 2 einfügen → speichern.

## Schritte mit der CLI
Schritt 1, im Konto `111122223333`:
```bash
export AWS_REGION=eu-central-1
cat > repo-policy.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "FremdesKontoPull",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::444455556666:root" },
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage"
      ]
    }
  ]
}
EOF
aws ecr set-repository-policy --repository-name webshop --policy-text file://repo-policy.json
```
Schritt 2, im Konto `444455556666`. Hier für die Rolle `image-leser`, die es schon gibt:
```bash
cat > pull-policy.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "ecr:GetAuthorizationToken", "Resource": "*" },
    {
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage"
      ],
      "Resource": "arn:aws:ecr:eu-central-1:111122223333:repository/webshop"
    }
  ]
}
EOF
aws iam put-role-policy --role-name image-leser --policy-name ecr-pull-fremd \
  --policy-document file://pull-policy.json
```
ECS im Konto `444455556666`: Die Execution Role mit `AmazonECSTaskExecutionRolePolicy` hat diese Rechte schon. In der Task Definition die volle URI `111122223333.dkr.ecr.eu-central-1.amazonaws.com/webshop:v1` eintragen.

## Prüfen, ob es geht
Mit den Zugangsdaten von Konto `444455556666`:
```bash
REG=111122223333.dkr.ecr.eu-central-1.amazonaws.com
aws ecr get-login-password --region eu-central-1 | docker login --username AWS --password-stdin $REG
docker pull $REG/webshop:v1
```
Erwartet: `Login Succeeded`, danach wird das Image geladen.

## Typische Fehler
- `403 Forbidden` oder `not authorized to perform: ecr:BatchGetImage` → beide Policys prüfen, eine Seite fehlt.
- Login scheitert → `ecr:GetAuthorizationToken` mit `"Resource": "*"` ergänzen.
- `Invalid parameter ... Principal` → Kontonummer prüfen.
- Repository mit eigenem KMS-Key, Pull scheitert mit KMS-Meldung → prüfen, ob der Key aktiv ist und die Grants von ECR noch da sind: [Verschlüsselung mit KMS](verschluesselung-mit-kms.md).
- Lambda im anderen Konto scheitert → Repository Policy braucht zusätzlich `lambda.amazonaws.com`: [AWS: Lambda mit Image aus anderem Konto](https://docs.aws.amazon.com/lambda/latest/dg/images-create.html).

## Aufräumen
```bash
# Konto 111122223333
aws ecr delete-repository-policy --repository-name webshop
# Konto 444455556666
aws iam delete-role-policy --role-name image-leser --policy-name ecr-pull-fremd
```

## Mehr dazu
- [AWS: Beispiele für Repository Policys](https://docs.aws.amazon.com/AmazonECR/latest/userguide/repository-policy-examples.html)
- [Policy-Vorlage](../../Policy/ecr/ecr-repository-policy-anderes-konto.md)
- [Replikation](replikation-in-andere-region.md)
