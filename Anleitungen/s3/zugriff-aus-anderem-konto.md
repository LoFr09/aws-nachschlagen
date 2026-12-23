[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Bucket für ein anderes AWS-Konto freigeben

**Dienst:** S3 · **Stichwörter:** s3, cross-account, anderes konto, fremdes konto, kontoübergreifend, bucket policy, principal, AccessDenied, kms:Decrypt, bucket owner enforced

## Ziel
Eine Rolle im Konto B (`444455556666`) liest und schreibt im Bucket von Konto A (`111122223333`).

## Voraussetzungen
- Bucket `firma-reports` in Konto A.
- Rolle `partner-rolle` in Konto B.
- CLI-Profile `konto-a` und `konto-b`.

Beide Seiten müssen erlauben: die Bucket Policy in A und die IAM-Policy in B.

## Schritte in der Konsole
1. Konto A: S3 → Bucket → **Permissions** → **Bucket policy** → **Edit**.
2. Erste Policy unten einfügen → **Save changes**.
3. Konto B: IAM → **Roles** → `partner-rolle` → **Add permissions** → **Create inline policy** → **JSON**.
4. Zweite Policy unten einfügen → **Next** → Name `bucket-konto-a` → **Create policy**.

## Schritte mit der CLI
```bash
BUCKET=firma-reports

# 1. Konto A: Bucket Policy (ersetzt eine bestehende)
cat > bucket-policy.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "KontoBListe",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::444455556666:role/partner-rolle" },
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::firma-reports"
    },
    {
      "Sid": "KontoBObjekte",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::444455556666:role/partner-rolle" },
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::firma-reports/*"
    }
  ]
}
EOF
aws s3api put-bucket-policy --bucket $BUCKET \
  --policy file://bucket-policy.json --profile konto-a

# 2. Konto B: Rechte für die Rolle
cat > rolle-policy.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::firma-reports"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::firma-reports/*"
    }
  ]
}
EOF
aws iam put-role-policy --role-name partner-rolle \
  --policy-name bucket-konto-a \
  --policy-document file://rolle-policy.json --profile konto-b
```
Ganzes Konto B statt einer Rolle: Principal `arn:aws:iam::444455556666:root`.

Bucket mit eigenem KMS-Key: Die Rolle braucht `kms:Decrypt` und `kms:GenerateDataKey` auf den Key, in der Key Policy (Konto A) **und** in der IAM-Policy (Konto B). Der Key `aws/s3` geht nicht kontoübergreifend.

## Prüfen, ob es geht
Als `partner-rolle` in Konto B (z. B. auf einer EC2-Instanz mit dieser Rolle):
```bash
aws sts get-caller-identity
# erwartet: Account 444455556666, Arn mit partner-rolle

echo "hallo aus B" > b.txt
aws s3 cp b.txt s3://firma-reports/b.txt
aws s3 ls s3://firma-reports/
# erwartet: upload klappt, b.txt steht in der Liste
```

## Typische Fehler
- `AccessDenied`, obwohl die Bucket Policy stimmt → IAM-Policy in Konto B fehlt.
- `Invalid principal in policy` → die Rolle existiert in Konto B nicht oder ist falsch geschrieben.
- `AccessDenied` nur bei verschlüsselten Dateien → KMS-Rechte fehlen, siehe oben.
- Rolle gelöscht und neu angelegt, Zugriff weg → Bucket Policy neu speichern.

## Aufräumen
```bash
aws s3 rm s3://$BUCKET/b.txt --profile konto-a
aws iam delete-role-policy --role-name partner-rolle --policy-name bucket-konto-a --profile konto-b
aws s3api delete-bucket-policy --bucket $BUCKET --profile konto-a
```

## Mehr dazu
- [AWS: Bucket für anderes Konto freigeben](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-walkthroughs-managing-access-example2.html)
- [Policy: anderes Konto](../../Policy/s3/s3-bucket-policy-anderes-konto.md)
- [Rolle für ein anderes Konto](../iam/rolle-fuer-anderes-konto.md)
