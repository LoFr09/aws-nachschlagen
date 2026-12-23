[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Rechte über Tags geben (ABAC)

**Dienst:** IAM, EC2 · **Stichwörter:** abac, tags, aws:PrincipalTag, aws:ResourceTag, attribute based access control, team, nur eigene instanzen, start stop nach tag, dry-run, UnauthorizedOperation

## Ziel
Eine Policy für alle Teams: Wer das Tag `Team=web` hat, startet und stoppt nur Instanzen mit `Team=web`.

## Voraussetzungen
Zwei EC2-Instanzen. Gestoppt wird im Test nichts, er läuft mit `--dry-run`.

## Schritte in der Konsole
1. EC2 → erste Instanz → Tab **Tags** → **Manage tags** → `Team` = `web` → **Save**. Zweite Instanz: `Team` = `db`.
2. IAM → **Policies** → **Create policy** → **JSON** → Policy aus Schritt 2 der CLI → **Next** → Name `instanzen-eigenes-team` → **Create policy**.
3. **Roles** → **Create role** → **AWS account** → **This account** → **Next** → Policy ankreuzen → **Next** → Name `team-web-rolle`.
4. Unten bei Tags `Team` = `web` eintragen → **Create role**.

## Schritte mit der CLI
```bash
KONTO=$(aws sts get-caller-identity --query Account --output text)
REGION=eu-central-1
INSTANZ_WEB=i-0123456789abcdef0     # deine erste Instanz
INSTANZ_DB=i-0fedcba9876543210      # deine zweite Instanz

# 1. Instanzen taggen
aws ec2 create-tags --region $REGION --resources $INSTANZ_WEB --tags Key=Team,Value=web
aws ec2 create-tags --region $REGION --resources $INSTANZ_DB --tags Key=Team,Value=db

# 2. Policy. <<'EOF', damit ${aws:...} stehen bleibt
cat > abac.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Ansehen",
      "Effect": "Allow",
      "Action": "ec2:DescribeInstances",
      "Resource": "*"
    },
    {
      "Sid": "NurEigenesTeam",
      "Effect": "Allow",
      "Action": ["ec2:StartInstances", "ec2:StopInstances"],
      "Resource": "arn:aws:ec2:*:*:instance/*",
      "Condition": {
        "StringEquals": { "aws:ResourceTag/Team": "${aws:PrincipalTag/Team}" }
      }
    }
  ]
}
EOF
aws iam create-policy --policy-name instanzen-eigenes-team \
  --policy-document file://abac.json

# 3. Rolle mit Tag Team=web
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
aws iam create-role --role-name team-web-rolle \
  --assume-role-policy-document file://trust.json --tags Key=Team,Value=web
aws iam attach-role-policy --role-name team-web-rolle \
  --policy-arn arn:aws:iam::$KONTO:policy/instanzen-eigenes-team
```
Bei Benutzern statt Rolle: `aws iam tag-user --user-name anna --tags Key=Team,Value=web`.

## Prüfen, ob es geht
```bash
aws configure set role_arn arn:aws:iam::$KONTO:role/team-web-rolle --profile team-web
aws configure set source_profile default --profile team-web
aws configure set region $REGION --profile team-web
sleep 10

aws ec2 stop-instances --dry-run --instance-ids $INSTANZ_WEB --profile team-web
# erwartet: DryRunOperation (= erlaubt)
aws ec2 stop-instances --dry-run --instance-ids $INSTANZ_DB --profile team-web
# erwartet: UnauthorizedOperation (= verboten)
```

## Typische Fehler
- Beides verboten → Tag fehlt an der Rolle oder an der Instanz → `aws iam list-role-tags --role-name team-web-rolle`.
- `web` und `Web` sind verschieden → Werte genau gleich schreiben.
- `ec2:DescribeInstances` mit Tag-Bedingung zeigt nichts → diese Aktion kann nicht nach Tag filtern → `Resource: "*"` lassen.
- Benutzer ändert einfach das Tag → `ec2:CreateTags` und `iam:TagRole` nicht erlauben.
- In der Policy steht `${}` leer → Heredoc ohne `'EOF'`.

## Aufräumen
```bash
aws iam detach-role-policy --role-name team-web-rolle \
  --policy-arn arn:aws:iam::$KONTO:policy/instanzen-eigenes-team
aws iam delete-role --role-name team-web-rolle
aws iam delete-policy --policy-arn arn:aws:iam::$KONTO:policy/instanzen-eigenes-team
aws ec2 delete-tags --region $REGION --resources $INSTANZ_WEB $INSTANZ_DB --tags Key=Team
rm abac.json trust.json
```
Den Abschnitt `[profile team-web]` aus `~/.aws/config` löschen. Instanzen, die nur zum Test da sind, beenden, sie kosten laufend.

## Mehr dazu
- [AWS: Tutorial ABAC](https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_attribute-based-access-control.html)
- [AWS: Zugriff mit Tags steuern](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_tags.html)
- [Policy: ABAC](../../Policy/iam/abac-tags.md)
