[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Permissions Boundary setzen

**Dienst:** IAM · **Stichwörter:** permissions boundary, grenze, maximale rechte, delegieren, put-role-permissions-boundary, put-user-permissions-boundary, iam:PermissionsBoundary, implicit deny, no permissions boundary allows

## Ziel
Die Rolle `entwickler-rolle` hat `AdministratorAccess`, kann aber wegen der Boundary `Grenze` nur S3 und CloudWatch Logs benutzen.

## Voraussetzungen
Regel: Erlaubt ist nur, was **Policy und Boundary** beide erlauben. Eine Boundary allein gibt keine Rechte.

## Schritte in der Konsole
1. IAM → **Policies** → **Create policy** → **JSON** → Boundary aus Schritt 1 der CLI einfügen → **Next** → Name `Grenze` → **Create policy**.
2. **Roles** → **Create role** → **AWS account** → **This account** → **Next** → `AdministratorAccess` ankreuzen → **Next** → Name `entwickler-rolle` → **Create role**.
3. **Policies** → `Grenze` → Tab **Entities attached** → **Set this policy as a permissions boundary**.
4. `entwickler-rolle` ankreuzen → **Set permissions boundary**. Benutzer gehen genauso.

## Schritte mit der CLI
```bash
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. Boundary ist eine normale Policy
cat > grenze.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": ["s3:*", "logs:*"], "Resource": "*" }
  ]
}
EOF
aws iam create-policy --policy-name Grenze --policy-document file://grenze.json

# 2. Testrolle, die du selbst übernehmen kannst
cat > trust.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::$KONTO:root" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
aws iam create-role --role-name entwickler-rolle \
  --assume-role-policy-document file://trust.json \
  --permissions-boundary arn:aws:iam::$KONTO:policy/Grenze
aws iam attach-role-policy --role-name entwickler-rolle \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
```
Bestehende Rolle oder Benutzer:
```bash
aws iam put-role-permissions-boundary --role-name entwickler-rolle \
  --permissions-boundary arn:aws:iam::$KONTO:policy/Grenze
aws iam put-user-permissions-boundary --user-name anna \
  --permissions-boundary arn:aws:iam::$KONTO:policy/Grenze
```
Jemand soll Rollen anlegen dürfen, aber nur **mit** dieser Boundary: [Policy dafür](../../Policy/iam/permission-boundary.md).

## Prüfen, ob es geht
```bash
aws configure set role_arn arn:aws:iam::$KONTO:role/entwickler-rolle --profile grenztest
aws configure set source_profile default --profile grenztest
aws configure set region eu-central-1 --profile grenztest
sleep 10

aws s3 ls --profile grenztest                   # erwartet: geht
aws ec2 describe-instances --profile grenztest  # erwartet: UnauthorizedOperation
```

## Typische Fehler
- Alles verboten → die Rolle hat nur eine Boundary, keine Policy → Policy anhängen.
- Fehlermeldung nennt `no permissions boundary allows` → Aktion fehlt in der Boundary → dort ergänzen.
- `delete-policy` scheitert → Boundary hängt noch irgendwo → zuerst entfernen.

## Aufräumen
```bash
aws iam detach-role-policy --role-name entwickler-rolle \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
aws iam delete-role-permissions-boundary --role-name entwickler-rolle
aws iam delete-role --role-name entwickler-rolle
# Nur falls oben bei anna gesetzt:
# aws iam delete-user-permissions-boundary --user-name anna
aws iam delete-policy --policy-arn arn:aws:iam::$KONTO:policy/Grenze
rm grenze.json trust.json
```
Reihenfolge einhalten: Ohne Boundary gelten sofort alle Admin-Rechte. Den Abschnitt `[profile grenztest]` aus `~/.aws/config` löschen.

## Mehr dazu
- [AWS: Permissions Boundaries](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html)
- [Rolle übernehmen](rolle-uebernehmen-assume-role.md)
