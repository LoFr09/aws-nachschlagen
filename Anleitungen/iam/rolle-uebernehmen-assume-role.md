[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Rolle übernehmen (Assume Role)

**Dienst:** IAM, STS · **Stichwörter:** assume role, sts, switch role, rolle wechseln, trust policy, temporäre zugangsdaten, profil, source_profile, get-caller-identity, AccessDenied sts:AssumeRole, MaxSessionDuration

## Ziel
Benutzer `anna` hat selbst kaum Rechte. Sie übernimmt die Rolle `s3-leser-rolle` im **gleichen Konto** und darf dann S3 lesen. Anderes Konto: [Rolle für ein anderes Konto](rolle-fuer-anderes-konto.md).

## Voraussetzungen
- IAM-Benutzer `anna` mit CLI-Profil `anna`: [Benutzer anlegen](benutzer-und-gruppe-anlegen.md).
- Als Root geht es nicht.
- Es braucht **zwei** Seiten: Trust Policy der Rolle **und** `sts:AssumeRole` beim Benutzer.

## Schritte in der Konsole
1. IAM → **Roles** → **Create role** → **AWS account** → **This account** → **Next**.
2. `AmazonS3ReadOnlyAccess` ankreuzen → **Next**.
3. Name `s3-leser-rolle` → **Create role**.
4. **Users** → `anna` → **Add permissions** → **Create inline policy** → **JSON** → `assume.json` aus Schritt 2 der CLI → **Next** → Name `darf-s3-leser-werden` → **Create policy**.
5. Als `anna` anmelden → Benutzername oben rechts → **Switch role**.
6. Konto `111122223333`, Rolle `s3-leser-rolle` → **Switch Role**.
7. Zurück: Rollenname oben rechts → **Switch back**.

## Schritte mit der CLI
```bash
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. Rolle. Trust Policy: wer darf sie übernehmen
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
aws iam create-role --role-name s3-leser-rolle \
  --assume-role-policy-document file://trust.json
aws iam attach-role-policy --role-name s3-leser-rolle \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

# 2. anna darf genau diese Rolle übernehmen
cat > assume.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::$KONTO:role/s3-leser-rolle"
    }
  ]
}
EOF
aws iam put-user-policy --user-name anna \
  --policy-name darf-s3-leser-werden --policy-document file://assume.json

# 3. Profil: die CLI holt und erneuert die Zugangsdaten selbst
aws configure set role_arn arn:aws:iam::$KONTO:role/s3-leser-rolle --profile s3-leser
aws configure set source_profile anna --profile s3-leser
aws configure set region eu-central-1 --profile s3-leser
```
`:root` in der Trust Policy heisst «das ganze Konto», nicht der Root-Benutzer.

## Prüfen, ob es geht
```bash
aws sts get-caller-identity --profile s3-leser --query Arn --output text
# erwartet: arn:aws:sts::111122223333:assumed-role/s3-leser-rolle/...
aws s3 ls --profile s3-leser     # erwartet: Liste der Buckets
aws s3 ls --profile anna         # erwartet: AccessDenied
```

## Typische Fehler
- `not authorized to perform: sts:AssumeRole` → eine Seite fehlt → Trust Policy **und** Policy bei `anna` prüfen.
- Direkt nach dem Anlegen `AccessDenied` → IAM braucht ein paar Sekunden → wiederholen.
- Eigene Rechte sind weg → normal, es gelten nur die der Rolle → ohne `--profile s3-leser` arbeiten.
- `DurationSeconds exceeds the MaxSessionDuration` → Standard ist 1 Stunde → an der Rolle erhöhen. Von Rolle zu Rolle bleibt es bei 1 Stunde.

## Aufräumen
```bash
aws iam delete-user-policy --user-name anna --policy-name darf-s3-leser-werden
aws iam detach-role-policy --role-name s3-leser-rolle \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
aws iam delete-role --role-name s3-leser-rolle
rm trust.json assume.json
```
Den Abschnitt `[profile s3-leser]` aus `~/.aws/config` löschen.

## Mehr dazu
- [AWS: Rolle mit der CLI übernehmen](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-cli.html)
- [AWS: Rolle in der Konsole wechseln](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-console.html)
- [Policy: Rolle übernehmen dürfen](../../Policy/iam/rolle-uebernehmen-duerfen.md)
