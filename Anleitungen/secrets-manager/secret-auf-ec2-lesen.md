[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Secret auf einer EC2-Instanz lesen

**Dienst:** Secrets Manager, EC2, IAM · **Stichwörter:** ec2, secret lesen, instance profile, GetSecretValue, python, boto3, Unable to locate credentials, AccessDeniedException, kein passwort im code

## Ziel
Eine Instanz liest `demo/ec2/db` über ihre Rolle. Auf der Instanz liegen keine Zugangsdaten.

## Voraussetzungen
`jq` ist installiert. Default VPC in `eu-central-1`. Instanz und Secret kosten laufend. Für den Weg in der Konsole gibt es beide schon.

## Schritte in der Konsole
1. IAM → **Roles** → **Create role** → **AWS service** → **EC2** → Policy `AmazonSSMManagedInstanceCore` → Name `secret-leser`.
2. Rolle öffnen → **Add permissions** → **Create inline policy** → `secret-policy.json` aus Schritt 2 der CLI, mit deiner Secret-ARN.
3. EC2 → Instanz wählen → **Actions** → **Security** → **Modify IAM role** → `secret-leser` → **Update IAM role**.
4. **Connect** → **Session Manager** → **Connect** → Befehl aus «Prüfen» ausführen.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1

# 1. Secret
umask 077
aws secretsmanager get-random-password --exclude-punctuation \
  --query RandomPassword --output text |
  jq -R '{username: "app", password: .}' > secret.json
SECRET_ARN=$(aws secretsmanager create-secret --name demo/ec2/db \
  --secret-string file://secret.json --query ARN --output text)
rm -f secret.json

# 2. Rolle, die genau dieses Secret lesen darf
cat > trust-ec2.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ec2.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
cat > secret-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "secretsmanager:GetSecretValue", "Resource": "$SECRET_ARN" }
  ]
}
EOF
aws iam create-role --role-name secret-leser --assume-role-policy-document file://trust-ec2.json
aws iam put-role-policy --role-name secret-leser \
  --policy-name secret-lesen --policy-document file://secret-policy.json
aws iam attach-role-policy --role-name secret-leser \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore

# 3. Instance Profile
aws iam create-instance-profile --instance-profile-name secret-leser
aws iam add-role-to-instance-profile \
  --instance-profile-name secret-leser --role-name secret-leser
sleep 15

# 4. Instanz starten
AMI_ID=$(aws ssm get-parameter \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --query Parameter.Value --output text)
INSTANCE_ID=$(aws ec2 run-instances --image-id "$AMI_ID" --instance-type t3.micro \
  --iam-instance-profile Name=secret-leser --metadata-options HttpTokens=required \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-status-ok --instance-ids "$INSTANCE_ID"

# 5. Auf die Instanz verbinden (Session Manager Plugin nötig, sonst Konsole)
aws ssm start-session --target "$INSTANCE_ID"
```
In einem Skript auf der Instanz (vorher `sudo dnf install -y python3-boto3`):
```python
import json
import boto3

client = boto3.client("secretsmanager", region_name="eu-central-1")
werte = json.loads(client.get_secret_value(SecretId="demo/ec2/db")["SecretString"])
print("Benutzer:", werte["username"])
```

## Prüfen, ob es geht
**Auf der Instanz:**
```bash
aws secretsmanager get-secret-value --secret-id demo/ec2/db --region eu-central-1 \
  --query SecretString --output text |
  python3 -c 'import json,sys; print(json.load(sys.stdin)["username"])'
```
Erwartet: `app`.

## Typische Fehler
- `Unable to locate credentials` → Instanz hat kein Instance Profile.
- `AccessDeniedException` → ARN in der Policy falsch → ganze ARN mit den 6 Zeichen am Ende nehmen.
- `You must specify a region` → `--region eu-central-1` mitgeben.
- Befehl hängt → privates Subnetz ohne NAT → [Endpoint für Secrets Manager](zugriff-ueber-vpc-endpoint.md).

## Aufräumen
Zuerst die Sitzung mit `exit` verlassen.
```bash
aws ec2 terminate-instances --instance-ids "$INSTANCE_ID"
aws ec2 wait instance-terminated --instance-ids "$INSTANCE_ID"
aws iam remove-role-from-instance-profile \
  --instance-profile-name secret-leser --role-name secret-leser
aws iam delete-instance-profile --instance-profile-name secret-leser
aws iam delete-role-policy --role-name secret-leser --policy-name secret-lesen
aws iam detach-role-policy --role-name secret-leser \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role --role-name secret-leser
aws secretsmanager delete-secret --secret-id "$SECRET_ARN" --force-delete-without-recovery
rm -f trust-ec2.json secret-policy.json
```

## Mehr dazu
- [AWS: Secret mit der CLI lesen](https://docs.aws.amazon.com/secretsmanager/latest/userguide/retrieving-secrets_cli.html)
- [AWS: Secret mit Python lesen](https://docs.aws.amazon.com/secretsmanager/latest/userguide/retrieving-secrets-python-sdk.html)
- [Rolle für EC2](../iam/rolle-fuer-ec2-mit-instance-profile.md)
- [Policy: Secret lesen](../../Policy/secrets-ssm-kms/secret-lesen.md)
