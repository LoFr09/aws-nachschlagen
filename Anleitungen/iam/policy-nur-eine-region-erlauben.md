[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Nur eine Region erlauben

**Dienst:** IAM · **Stichwörter:** aws:RequestedRegion, region sperren, deny, NotAction, nur eu-central-1, us-east-1, explicit deny, globale dienste, region einschränken

## Ziel
Die Gruppe `entwickler` darf nur in `eu-central-1` arbeiten. Globale Dienste wie IAM und CloudFront gehen weiter.

## Voraussetzungen
- Gruppe `entwickler` mit ihren normalen Rechten: [Benutzer und Gruppe](benutzer-und-gruppe-anlegen.md). Diese Policy **erlaubt nichts**, sie verbietet nur.
- CLI-Profil `anna` eines Benutzers dieser Gruppe zum Testen.

## Schritte in der Konsole
1. IAM → **Policies** → **Create policy** → **JSON**.
2. Policy aus Schritt 1 der CLI einfügen → **Next**.
3. Name `nur-eu-central-1` → **Create policy**.
4. **User groups** → `entwickler` → **Permissions** → **Add permissions** → **Attach policies** → `nur-eu-central-1` ankreuzen → **Attach policies**.

## Schritte mit der CLI
```bash
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. Alles ausserhalb der Region verbieten, globale Dienste ausnehmen
cat > region.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NurEineRegion",
      "Effect": "Deny",
      "NotAction": [
        "cloudfront:*",
        "iam:*",
        "organizations:*",
        "route53:*",
        "sts:*",
        "support:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": { "aws:RequestedRegion": "eu-central-1" }
      }
    }
  ]
}
EOF
aws iam create-policy --policy-name nur-eu-central-1 --policy-document file://region.json

# 2. An die Gruppe
aws iam attach-group-policy --group-name entwickler \
  --policy-arn arn:aws:iam::$KONTO:policy/nur-eu-central-1
```
Brauchst du Zertifikate für CloudFront (`us-east-1`), `"acm:*"` in die Liste `NotAction` aufnehmen.

## Prüfen, ob es geht
```bash
sleep 10
aws ec2 describe-vpcs --region eu-central-1 --profile anna --query 'Vpcs[].VpcId'
# erwartet: Liste (wenn anna EC2 lesen darf)
aws ec2 describe-vpcs --region eu-west-1 --profile anna
# erwartet: UnauthorizedOperation ... explicit deny
aws iam get-user --profile anna --query User.UserName
# erwartet: geht weiter (wenn anna iam:GetUser darf)
```

## Typische Fehler
- Auch in `eu-central-1` geht nichts → es fehlt eine Policy, die etwas erlaubt.
- IAM oder CloudFront plötzlich verboten → fehlt in `NotAction` → ergänzen. Ihre Aufrufe laufen über `us-east-1`.
- Du sperrst dich selbst aus → nie zuerst an den eigenen Admin hängen, mit einem Testbenutzer probieren.
- Mehrere Regionen → `"aws:RequestedRegion": ["eu-central-1", "eu-west-1"]`.

## Aufräumen
```bash
aws iam detach-group-policy --group-name entwickler \
  --policy-arn arn:aws:iam::$KONTO:policy/nur-eu-central-1
aws iam delete-policy --policy-arn arn:aws:iam::$KONTO:policy/nur-eu-central-1
rm region.json
```

## Mehr dazu
- [AWS: Beispiel Region sperren](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_examples_aws_deny-requested-region.html)
- [AWS: aws:RequestedRegion](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html)
- [Policy: nur eine Region](../../Policy/iam/nur-eine-region.md)
