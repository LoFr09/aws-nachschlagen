[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Rolle für EC2 anlegen und als Instance Profile an die Instanz hängen

**Dienst:** IAM · **Stichwörter:** iam role, rolle, instance profile, instanzprofil, trust policy, assume role, ec2 rolle, ssm core, amazonssmmanagedinstancecore, associate-iam-instance-profile, unable to locate credentials, service role

## Ziel

Eine Rolle anlegen, die EC2 übernehmen darf, ihr Rechte geben und sie über ein Instance Profile an eine Instanz hängen. Programme auf der Instanz bekommen so Rechte ohne Access Keys.

## Voraussetzungen

Die Policy mit den nötigen Rechten existiert oder ist eine AWS managed Policy, siehe [eigene-policy-anlegen-und-anhaengen.md](eigene-policy-anlegen-und-anhaengen.md).

**Reihenfolge:** Rolle zuerst, dann die Instanz starten. User Data läuft nur beim ersten Start. Hat die Instanz dann noch keine Rolle, scheitert jeder AWS-Aufruf im Skript.

## Schritte in der Konsole

1. IAM öffnen, links **Roles**, dann **Create role**.
2. **Trusted entity type**: **AWS service**. Bei **Service or use case** **EC2** wählen, als Use case EC2. **Next**.
3. Policys ankreuzen, z. B. `AmazonSSMManagedInstanceCore` für Session Manager und die eigene Policy. **Next**.
4. **Role name**: z. B. `report-ec2-rolle`. **Create role**.
   Die Konsole legt dabei automatisch ein Instance Profile mit demselben Namen an.
5. Neue Instanz: beim Start unter **Advanced details** bei **IAM instance profile** die Rolle wählen.
6. Laufende Instanz: EC2 → Instanz markieren → **Actions** → **Security** → **Modify IAM role**, Rolle wählen, speichern.

## Schritte mit der CLI

Mit der CLI musst du das Instance Profile selbst anlegen.

```bash
# 1. Trust Policy: EC2 darf die Rolle uebernehmen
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

# 2. Rolle anlegen
aws iam create-role \
  --role-name report-ec2-rolle \
  --assume-role-policy-document file://trust-ec2.json

# 3. Rechte anhaengen (Session Manager + eigene Policy)
aws iam attach-role-policy --role-name report-ec2-rolle \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam attach-role-policy --role-name report-ec2-rolle \
  --policy-arn arn:aws:iam::111122223333:policy/report-bucket-lesen

# 4. Instance Profile anlegen und Rolle hineinlegen
aws iam create-instance-profile --instance-profile-name report-ec2-rolle
aws iam add-role-to-instance-profile \
  --instance-profile-name report-ec2-rolle \
  --role-name report-ec2-rolle

# 5a. Neue Instanz mit Profil starten (restliche Optionen siehe EC2-Anleitung)
#     aws ec2 run-instances ... --iam-instance-profile Name=report-ec2-rolle

# 5b. Laufender Instanz das Profil geben
INSTANCE_ID=i-0123456789abcdef0
aws ec2 associate-iam-instance-profile \
  --instance-id "$INSTANCE_ID" \
  --iam-instance-profile Name=report-ec2-rolle
```

Hat die Instanz schon ein Profil, geht `associate` nicht. Dann tauschen:

```bash
ASSOC_ID=$(aws ec2 describe-iam-instance-profile-associations \
  --filters Name=instance-id,Values="$INSTANCE_ID" \
  --query 'IamInstanceProfileAssociations[0].AssociationId' --output text)
aws ec2 replace-iam-instance-profile-association \
  --association-id "$ASSOC_ID" \
  --iam-instance-profile Name=report-ec2-rolle
```

## Prüfen, ob es geht

```bash
# Hat die Instanz das Profil?
aws ec2 describe-iam-instance-profile-associations \
  --filters Name=instance-id,Values="$INSTANCE_ID" \
  --query 'IamInstanceProfileAssociations[].[State,IamInstanceProfile.Arn]'
# erwartet: associated, ...:instance-profile/report-ec2-rolle

# Steckt die Rolle im Profil?
aws iam get-instance-profile --instance-profile-name report-ec2-rolle \
  --query 'InstanceProfile.Roles[].RoleName'
```

Auf der Instanz selbst (z. B. über Session Manager):

```bash
aws sts get-caller-identity
# erwartet: "Arn": "arn:aws:sts::111122223333:assumed-role/report-ec2-rolle/i-..."
```

## Typische Fehler

- Im Log `cloud-init-output.log` steht `Unable to locate credentials` → Instanz wurde vor der Rolle gestartet, User Data lief ohne Rechte → Rolle anhängen und die Schritte aus der User Data von Hand nachholen oder die Instanz neu erstellen.
- Rolle per CLI angelegt, aber in der Konsole beim Instanzstart nicht wählbar → Instance Profile fehlt → `create-instance-profile` und `add-role-to-instance-profile`.
- Instanz taucht in Session Manager nicht auf → `AmazonSSMManagedInstanceCore` fehlt, oder die Instanz kommt nicht zu den SSM-Endpunkten (kein NAT, keine VPC Endpoints `ssm`, `ssmmessages`, `ec2messages`).
- Falsche Trust Policy (z. B. `lambda.amazonaws.com`) → EC2 kann die Rolle nicht übernehmen → Principal muss `ec2.amazonaws.com` sein.
- Rolle zu breit (`Resource: "*"`) → Rechte auf die konkrete ARN einschränken.

## Aufräumen

Reihenfolge, sonst scheitert `delete-role`:

```bash
# 1. Instanz loest das Profil (oder Instanz wird terminiert)
aws ec2 disassociate-iam-instance-profile --association-id "$ASSOC_ID"
# 2. Rolle aus dem Profil, Profil loeschen
aws iam remove-role-from-instance-profile --instance-profile-name report-ec2-rolle --role-name report-ec2-rolle
aws iam delete-instance-profile --instance-profile-name report-ec2-rolle
# 3. Policys abhaengen (Inline-Policys mit delete-role-policy)
aws iam detach-role-policy --role-name report-ec2-rolle --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam detach-role-policy --role-name report-ec2-rolle --policy-arn arn:aws:iam::111122223333:policy/report-bucket-lesen
# 4. Rolle loeschen
aws iam delete-role --role-name report-ec2-rolle
```

## Passende Policys

- [../../Policy/vertrauen/trust-ec2.md](../../Policy/vertrauen/trust-ec2.md)
- [../../Policy/ec2/ec2-rolle-s3-lesen.md](../../Policy/ec2/ec2-rolle-s3-lesen.md)
- [../../Policy/ec2/ec2-ssm-session-manager.md](../../Policy/ec2/ec2-ssm-session-manager.md)
- [../../Policy/iam/iam-passrole.md](../../Policy/iam/iam-passrole.md)
- [../../Policy/secrets-ssm-kms/secret-lesen.md](../../Policy/secrets-ssm-kms/secret-lesen.md)
- [../../Policy/secrets-ssm-kms/ssm-parameter-lesen.md](../../Policy/secrets-ssm-kms/ssm-parameter-lesen.md)
- [../../Policy/grundlagen/service-linked-rollen.md](../../Policy/grundlagen/service-linked-rollen.md)
