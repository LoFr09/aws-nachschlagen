[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Secret aus einem anderen Konto lesen (Resource Policy)

**Dienst:** Secrets Manager, KMS, IAM · **Stichwörter:** secrets manager, cross-account, resource policy, put-resource-policy, kms key policy, anderes konto, AccessDeniedException, aws/secretsmanager

## Ziel
Die Rolle `partner-app` in Konto `444455556666` (B) liest `demo/partner` aus Konto `111122223333` (A).

## Voraussetzungen
- CLI-Profil `konto-a` und `konto-b`, je mit Adminrechten.
- Drei Stellen müssen erlauben: Secret in A, KMS-Key in A, IAM-Policy in B.
- Ein eigener KMS-Key ist Pflicht, `aws/secretsmanager` geht nicht kontoübergreifend. Key und Secret kosten laufend.

## Schritte in der Konsole
1. Konto B: IAM → Rolle `partner-app` anlegen (**AWS account** → **This account**).
2. Konto A: KMS → **Create key** → **Symmetric** → Alias `partner-secret`, Key Policy aus Schritt 2.
3. Konto A: Secrets Manager → **Store a new secret** → **Encryption key** `partner-secret` → Name `demo/partner`.
4. Konto A: Secret öffnen → **Overview** → **Resource permissions** → **Edit permissions** → JSON aus Schritt 4 → **Save**.
5. Konto B: Rolle öffnen → **Add permissions** → **Create inline policy** → JSON aus Schritt 5.

## Schritte mit der CLI
```bash
KONTO_A=111122223333
KONTO_B=444455556666
export AWS_REGION=eu-central-1

# 1. Konto B: Rolle
cat > trust.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::$KONTO_B:root" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
aws iam create-role --profile konto-b --role-name partner-app \
  --assume-role-policy-document file://trust.json
sleep 10

# 2. Konto A: KMS-Key, Rolle aus B darf entschlüsseln
cat > key-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "KontoVerwaltetKey",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::$KONTO_A:root" },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "PartnerDarfEntschluesseln",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::$KONTO_B:role/partner-app" },
      "Action": ["kms:Decrypt", "kms:DescribeKey"],
      "Resource": "*"
    }
  ]
}
EOF
KEY_ARN=$(aws kms create-key --profile konto-a --policy file://key-policy.json \
  --query KeyMetadata.Arn --output text)
aws kms create-alias --profile konto-a --alias-name alias/partner-secret \
  --target-key-id "$KEY_ARN"

# 3. Konto A: Secret mit diesem Key
umask 077
aws secretsmanager get-random-password --profile konto-a \
  --query RandomPassword --output text | tr -d '\n' > wert.txt
SECRET_ARN=$(aws secretsmanager create-secret --profile konto-a --name demo/partner \
  --kms-key-id "$KEY_ARN" --secret-string file://wert.txt --query ARN --output text)
rm -f wert.txt

# 4. Konto A: Resource Policy am Secret
cat > secret-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::$KONTO_B:role/partner-app" },
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "*"
    }
  ]
}
EOF
aws secretsmanager put-resource-policy --profile konto-a --secret-id "$SECRET_ARN" \
  --resource-policy file://secret-policy.json --block-public-policy

# 5. Konto B: Rolle darf Secret und Key benutzen
cat > rollen-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "secretsmanager:GetSecretValue", "Resource": "$SECRET_ARN" },
    { "Effect": "Allow", "Action": "kms:Decrypt", "Resource": "$KEY_ARN" }
  ]
}
EOF
aws iam put-role-policy --profile konto-b --role-name partner-app \
  --policy-name partner-secret-lesen --policy-document file://rollen-policy.json
```

## Prüfen, ob es geht
```bash
# Profil, das die Rolle in Konto B annimmt
aws configure set profile.partner.role_arn "arn:aws:iam::$KONTO_B:role/partner-app"
aws configure set profile.partner.source_profile konto-b

aws secretsmanager get-secret-value --profile partner --secret-id "$SECRET_ARN" --query Name
```
Erwartet: `"demo/partner"`.

## Typische Fehler
- Secret nicht gefunden → nur der Name benutzt → aus einem anderen Konto immer die ganze ARN.
- `AccessDeniedException` mit KMS im Text → Key Policy in A oder `kms:Decrypt` in B fehlt.
- `AccessDeniedException` ohne KMS → Resource Policy in A oder IAM-Policy in B fehlt.
- `MalformedPolicyDocumentException` → Rolle aus B existiert noch nicht → kurz warten, wiederholen.

## Aufräumen
```bash
aws secretsmanager delete-secret --profile konto-a --secret-id "$SECRET_ARN" \
  --force-delete-without-recovery
aws kms delete-alias --profile konto-a --alias-name alias/partner-secret
aws kms schedule-key-deletion --profile konto-a --key-id "$KEY_ARN" --pending-window-in-days 7
aws iam delete-role-policy --profile konto-b --role-name partner-app \
  --policy-name partner-secret-lesen
aws iam delete-role --profile konto-b --role-name partner-app
rm -f trust.json key-policy.json secret-policy.json rollen-policy.json
```
Das Profil `partner` von Hand aus `~/.aws/config` löschen.

## Mehr dazu
- [AWS: Zugriff aus anderem Konto](https://docs.aws.amazon.com/secretsmanager/latest/userguide/auth-and-access_examples_cross.html)
- [AWS: Resource Policys](https://docs.aws.amazon.com/secretsmanager/latest/userguide/auth-and-access_resource-policies.html)
- [Key Policy anpassen](../kms/key-policy-anpassen.md)
- [Rolle für anderes Konto](../iam/rolle-fuer-anderes-konto.md)
