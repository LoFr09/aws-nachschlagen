[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Rolle für ein anderes Konto (Cross-Account)

**Dienst:** IAM, STS · **Stichwörter:** cross account, anderes konto, trust policy, external id, sts:ExternalId, fremdes konto, partner, assume role, bucket in anderem konto

## Ziel
Benutzer im Konto **B** (`444455556666`) lesen den Bucket `daten-konto-a` im Konto **A** (`111122223333`). Dafür übernehmen sie dort eine Rolle.

## Voraussetzungen
- CLI-Profile `konto-a` und `konto-b`, beide mit Rechten auf IAM.
- Bucket `daten-konto-a` existiert in Konto A.
- Im Konto B gibt es die Gruppe `entwickler`.

## Schritte in der Konsole
**Konto A**
1. IAM → **Roles** → **Create role** → **AWS account** → **Another AWS account**.
2. Account ID `444455556666` → **Next**.
3. Keine Policy ankreuzen → **Next** → Name `partner-lesen` → **Create role**.
4. Rolle öffnen → **Add permissions** → **Create inline policy** → **JSON** → `lesen.json` aus Schritt 2 der CLI → **Next** → Name `bucket-lesen` → **Create policy**.

**Konto B**
1. **User groups** → `entwickler` → Tab **Permissions** → **Add permissions** → **Create inline policy** → **JSON** → `assume.json` aus Schritt 3 der CLI → **Next** → Name `darf-partner-lesen` → **Create policy**.
2. Als Benutzer dieser Gruppe: Name oben rechts → **Switch role** → `111122223333`, `partner-lesen` → **Switch Role**.

**Require external ID** nur für Drittfirmen anhaken. Mit External ID geht der Wechsel in der Konsole nicht mehr, nur per CLI.

## Schritte mit der CLI
```bash
# 1. Konto A: Rolle, der Konto B vertraut
cat > trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::444455556666:root" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
aws iam create-role --profile konto-a --role-name partner-lesen \
  --assume-role-policy-document file://trust.json

# 2. Konto A: was die Rolle darf
cat > lesen.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::daten-konto-a"
    },
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::daten-konto-a/*"
    }
  ]
}
EOF
aws iam put-role-policy --profile konto-a --role-name partner-lesen \
  --policy-name bucket-lesen --policy-document file://lesen.json

# 3. Konto B: Gruppe darf die Rolle übernehmen
cat > assume.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::111122223333:role/partner-lesen"
    }
  ]
}
EOF
aws iam put-group-policy --profile konto-b --group-name entwickler \
  --policy-name darf-partner-lesen --policy-document file://assume.json

# 4. Profil für die Rolle
aws configure set role_arn arn:aws:iam::111122223333:role/partner-lesen --profile partner
aws configure set source_profile konto-b --profile partner
```
Mit External ID: in `trust.json` nach `"Action"` ergänzen und das Profil erweitern.
```json
"Condition": { "StringEquals": { "sts:ExternalId": "vereinbarte-id-2027" } }
```
```bash
aws configure set external_id vereinbarte-id-2027 --profile partner
```

## Prüfen, ob es geht
```bash
aws sts get-caller-identity --profile partner --query '[Account,Arn]' --output text
# erwartet: 111122223333 ... assumed-role/partner-lesen/...
aws s3 ls s3://daten-konto-a --profile partner
# erwartet: Liste der Dateien
```

## Typische Fehler
- `AccessDenied` bei `sts:AssumeRole` → Schritt 1 oder 3 fehlt, Kontonummern vertauscht oder External ID falsch.
- Rolle übernommen, S3 trotzdem `AccessDenied` → Policy in Schritt 2 oder KMS-Key des Buckets.
- **Switch role** scheitert → External ID gesetzt → CLI benutzen.

## Aufräumen
```bash
aws iam delete-group-policy --profile konto-b --group-name entwickler \
  --policy-name darf-partner-lesen
aws iam delete-role-policy --profile konto-a --role-name partner-lesen --policy-name bucket-lesen
aws iam delete-role --profile konto-a --role-name partner-lesen
rm trust.json lesen.json assume.json
```
Den Abschnitt `[profile partner]` aus `~/.aws/config` löschen.

## Mehr dazu
- [AWS: Rolle für einen Benutzer oder ein Konto](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-user.html)
- [AWS: Tutorial mit zwei Konten](https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_cross-account-with-roles.html)
- [Trust Policy mit External ID](../../Policy/vertrauen/trust-anderes-konto-externalid.md)
- [S3-Zugriff aus anderem Konto per Bucket Policy](../s3/zugriff-aus-anderem-konto.md)
