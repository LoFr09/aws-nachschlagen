[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Launch Template für einen Webserver anlegen und neue Version erstellen

**Dienst:** EC2 · **Stichwörter:** launch template, startvorlage, version, default version, $latest, user data base64, auto scaling, security group im template, imdsv2, create-launch-template

## Ziel
Ein Launch Template mit AMI, Instanztyp, Security Group, Instance Profile, IMDSv2 und User Data. Es ist die Vorlage für Auto Scaling und für gleich aufgebaute Instanzen. Änderungen machst du als neue Version.

## Voraussetzungen
- Security Group: [security-group-webserver-ohne-ssh.md](security-group-webserver-ohne-ssh.md)
- Instance Profile mit `AmazonSSMManagedInstanceCore`, hier `web-ec2-rolle`: [../iam/rolle-fuer-ec2-mit-instance-profile.md](../iam/rolle-fuer-ec2-mit-instance-profile.md)
- User-Data-Skript `userdata.sh`: [webserver-mit-user-data-und-imdsv2.md](webserver-mit-user-data-und-imdsv2.md)

## Schritte in der Konsole
1. EC2 → Instances → **Launch Templates** → **Create launch template**.
2. **Launch template name:** `web-lt`. Für Auto Scaling das Häkchen bei der Auto-Scaling-Hilfe setzen («Provide guidance ... EC2 Auto Scaling»).
3. **Application and OS Images:** Amazon Linux 2023.
4. **Instance type:** `t3.micro`.
5. **Key pair:** keins wählen («Don't include in launch template»), wenn kein SSH verlangt ist.
6. **Network settings:** kein Subnet eintragen (das bestimmt später die Auto Scaling Group). **Security groups:** `web-sg`. Nicht leer lassen.
7. **Advanced details:** **IAM instance profile** `web-ec2-rolle`, **Metadata version** «V2 only (token required)», **User data** Skript einfügen.
8. **Create launch template**.

Neue Version: Template wählen → **Actions** → **Modify template (Create new version)** → ändern → **Create template version**. Danach unter **Actions** → **Set default version** die neue Version zur Standardversion machen, falls die Auto Scaling Group `$Default` benutzt.

## Schritte mit der CLI
```bash
AMI_ID=$(aws ssm get-parameter \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --query Parameter.Value --output text)

# Bei create-launch-template musst du die User Data selbst base64-kodieren
# (anders als bei run-instances). -w0 = ohne Zeilenumbrüche.
USERDATA_B64=$(base64 -w0 userdata.sh)

# Template-Daten als JSON-Datei schreiben
cat > lt-daten.json <<EOF
{
  "ImageId": "$AMI_ID",
  "InstanceType": "t3.micro",
  "IamInstanceProfile": { "Name": "web-ec2-rolle" },
  "SecurityGroupIds": ["$WEB_SG"],
  "MetadataOptions": { "HttpTokens": "required", "HttpEndpoint": "enabled" },
  "UserData": "$USERDATA_B64",
  "TagSpecifications": [
    { "ResourceType": "instance", "Tags": [ { "Key": "Name", "Value": "web-asg" } ] }
  ]
}
EOF

LT_ID=$(aws ec2 create-launch-template \
  --launch-template-name web-lt \
  --version-description "v1 apache mit instance-id" \
  --launch-template-data file://lt-daten.json \
  --query LaunchTemplate.LaunchTemplateId --output text)
```

Brauchen die Instanzen eine öffentliche IP und das Subnet vergibt keine automatisch, ersetzt du `SecurityGroupIds` durch ein Network Interface. **Beides zusammen geht nicht**, die Gruppen stehen dann unter `Groups`:
```json
"NetworkInterfaces": [
  { "DeviceIndex": 0, "AssociatePublicIpAddress": true, "Groups": ["sg-0123456789abcdef0"] }
]
```

Neue Version auf Basis der alten, nur ein Wert anders:
```bash
aws ec2 create-launch-template-version --launch-template-name web-lt \
  --source-version 1 --version-description "v2 t3.small" \
  --launch-template-data '{"InstanceType":"t3.small"}'

# Version 2 zur Standardversion machen
aws ec2 modify-launch-template --launch-template-name web-lt --default-version 2
```

## Prüfen, ob es geht
```bash
aws ec2 describe-launch-template-versions --launch-template-name web-lt \
  --query 'LaunchTemplateVersions[].{V:VersionNumber,Default:DefaultVersion,Typ:LaunchTemplateData.InstanceType,SG:LaunchTemplateData.SecurityGroupIds,IMDS:LaunchTemplateData.MetadataOptions.HttpTokens}' \
  --output table
```
Erwartet: Security Group gesetzt, `IMDS` = `required`. Danach eine Testinstanz aus dem Template starten und die Seite im Browser aufrufen, bevor du eine Auto Scaling Group daraus baust:
```bash
aws ec2 run-instances --launch-template LaunchTemplateName=web-lt,Version='$Latest' \
  --subnet-id "$PUB_A" --query 'Instances[0].InstanceId' --output text
```

## Typische Fehler
- Instanzen landen in der `default`-Security-Group, Port 80 zu → im Template keine Security Group eingetragen → neue Version mit `web-sg`.
- Instanzen starten, aber User Data läuft nicht oder ist Zeichensalat → in der CLI die User Data nicht base64-kodiert, oder doppelt kodiert → `base64 -w0` genau einmal.
- Fehler beim Start, Security Groups und Network Interfaces gleichzeitig angegeben → nur eins von beiden verwenden.
- Auto Scaling Group nimmt die Änderung nicht → Gruppe benutzt `$Default`, die neue Version ist aber nur `$Latest` → Default-Version setzen oder Gruppe auf `$Latest` stellen. Laufende Instanzen ändern sich nie von selbst, siehe [../auto-scaling/instance-refresh.md](../auto-scaling/instance-refresh.md).
- `$Latest` in der Shell ohne Anführungszeichen → Bash ersetzt `$Latest` durch nichts → immer `'$Latest'` in einfachen Anführungszeichen.

## Aufräumen
Erst die Auto Scaling Group löschen, die das Template benutzt. Dann:
```bash
aws ec2 delete-launch-template --launch-template-name web-lt
```
Das löscht alle Versionen.

## Passende Policys
- [../../Policy/iam/iam-passrole.md](../../Policy/iam/iam-passrole.md)
- [../../Policy/ec2/ec2-nur-kleine-instanzen.md](../../Policy/ec2/ec2-nur-kleine-instanzen.md)
- [../../Policy/vertrauen/trust-ec2.md](../../Policy/vertrauen/trust-ec2.md)
