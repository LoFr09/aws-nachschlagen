[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# SSM für alle Instanzen ohne eigenes Instance Profile

**Dienst:** SSM, EC2, IAM · **Stichwörter:** default host management configuration, dhmc, ohne instance profile, fleet manager, update-service-setting, AWSSystemsManagerDefaultEC2InstanceManagementRole, imdsv2, managed instance

## Ziel
Alle EC2-Instanzen einer Region erscheinen automatisch in Systems Manager, auch ohne eigene Rolle.

## Voraussetzungen
- SSM Agent ab Version `3.2.582.0`. Bei aktuellen Amazon-Linux-AMIs ist er vorhanden.
- Instanzen mit **IMDSv2**.
- Weg zu SSM: Internet, NAT Gateway oder [VPC Endpoints](../vpc/vpc-endpoints-s3-und-ssm.md).
- Gilt pro Region.

## Schritte in der Konsole
1. Systems Manager → **Fleet Manager**.
2. **Account management** → **Configure Default Host Management Configuration**.
3. **Enable Default Host Management Configuration** einschalten.
4. Die empfohlene Rolle wählen (die Konsole legt sie an).
5. **Configure**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
ROLLE=AWSSystemsManagerDefaultEC2InstanceManagementRole
SETTING=arn:aws:ssm:$AWS_REGION:$KONTO:servicesetting/ssm/managed-instance/default-ec2-instance-management-role

# 1. Rolle
cat > trust-ssm.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{ "Effect": "Allow", "Principal": { "Service": "ssm.amazonaws.com" }, "Action": "sts:AssumeRole" }]
}
EOF
aws iam create-role --role-name $ROLLE --path /service-role/ \
  --assume-role-policy-document file://trust-ssm.json
aws iam attach-role-policy --role-name $ROLLE \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedEC2InstanceDefaultPolicy

# 2. Einschalten
aws ssm update-service-setting --setting-id $SETTING \
  --setting-value service-role/$ROLLE

# 3. Falls eine Instanz IMDSv2 nicht verlangt
INSTANZ=i-0123456789abcdef0   # eigene Instance ID
aws ec2 modify-instance-metadata-options --instance-id $INSTANZ \
  --http-tokens required --http-endpoint enabled
```

## Prüfen, ob es geht
```bash
aws ssm get-service-setting --setting-id $SETTING \
  --query 'ServiceSetting.[SettingValue,Status]'

# bis zu 30 Minuten warten
aws ssm describe-instance-information \
  --query 'InstanceInformationList[].[InstanceId,PingStatus]' --output table
```
Erwartet: Name der Rolle, dann die Instanzen mit `Online`.

## Typische Fehler
- Instanz erscheint nicht → bis zu 30 Minuten warten, dann SSM Agent neu starten.
- Instanz mit eigenem Instance Profile erscheint nicht → hat das Profil `ssm:UpdateInstanceInformation`, gilt nur das Profil. Dort `AmazonSSMManagedInstanceCore` anhängen.
- Skripte auf der Instanz gehen nicht mehr → sie benutzen noch IMDSv1. Siehe [IMDSv2](../ec2/imdsv2-metadaten-mit-token-abfragen.md).
- Es eilt → schneller geht ein [Instance Profile](../iam/rolle-fuer-ec2-mit-instance-profile.md).

## Aufräumen
```bash
aws ssm reset-service-setting --setting-id $SETTING
aws iam detach-role-policy --role-name $ROLLE \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedEC2InstanceDefaultPolicy
aws iam delete-role --role-name $ROLLE
```

## Mehr dazu
- AWS: [Default Host Management Configuration](https://docs.aws.amazon.com/systems-manager/latest/userguide/fleet-manager-default-host-management-configuration.html)
- [Fehlersuche: Instanz erscheint nicht](fehlersuche-instanz-erscheint-nicht.md)
