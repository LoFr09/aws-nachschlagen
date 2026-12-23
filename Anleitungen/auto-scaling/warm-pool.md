[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Warm Pool: vorbereitete Instanzen für schnelles Hochskalieren

**Dienst:** EC2 Auto Scaling · **Stichwörter:** warm pool, vorgewärmte instanzen, Warmed:Stopped, Warmed:Pending:Wait, put-warm-pool, langer start, bootzeit, lifecycle hook, reuse on scale in, hibernated

## Ziel
Neben `warm-asg` liegen fertig eingerichtete, gestoppte Instanzen bereit (Warm Pool). Beim Hochskalieren müssen sie nur noch starten.

## Voraussetzungen
- VPC mit `firma-public-a` und `firma-public-b`, automatische öffentliche IP an: [../vpc/eigene-vpc-mit-subnetzen-anlegen.md](../vpc/eigene-vpc-mit-subnetzen-anlegen.md)
- Security Group `web-sg`: [../ec2/security-group-webserver-ohne-ssh.md](../ec2/security-group-webserver-ohne-ssh.md)

Der Lifecycle Hook (Wartepunkt) ist nötig, sonst stoppt AWS die Instanz mitten im Setup. Er wartet **zweimal**: beim Einrichten und beim Wechsel in Betrieb. Darum meldet sich das Skript bei jedem Start.

**Policy** für die Instanz-Rolle (`warm-policy.json`), Kontonummer anpassen:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "autoscaling:CompleteLifecycleAction",
      "Resource": "arn:aws:autoscaling:eu-central-1:111122223333:autoScalingGroup:*:autoScalingGroupName/warm-asg"
    }
  ]
}
```
**Trust Policy** (`trust-ec2.json`):
```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Principal": { "Service": "ec2.amazonaws.com" }, "Action": "sts:AssumeRole" }
  ]
}
```
**User Data** (`userdata-warm.sh`):
```bash
#!/bin/bash
# Setup, nur beim ersten Start. Scheitert es, wird die Instanz nach 10 Minuten ersetzt
dnf install -y httpd && systemctl enable --now httpd || exit 1

# Alles in diesem Ordner läuft bei jedem Start
cat > /var/lib/cloud/scripts/per-boot/fertig.sh <<'EOF'
#!/bin/bash
TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
ID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/instance-id)
# Hook abschliessen, mehrmals versuchen, falls er noch nicht wartet
for i in $(seq 30); do
  aws autoscaling complete-lifecycle-action --region eu-central-1 \
    --auto-scaling-group-name warm-asg --lifecycle-hook-name setup-fertig \
    --instance-id "$ID" --lifecycle-action-result CONTINUE && break
  sleep 10
done
EOF
chmod +x /var/lib/cloud/scripts/per-boot/fertig.sh

# Beim ersten Start selbst aufrufen
/var/lib/cloud/scripts/per-boot/fertig.sh
```

## Schritte in der Konsole
1. IAM → **Policies** → **Create policy** → **JSON**: Policy von oben, Name `warm-policy`.
2. IAM → **Roles** → **Create role** → **AWS service** → **EC2**: `warm-policy` anhängen, Name `warm-ec2-rolle`.
3. EC2 → **Launch Templates** → **Create launch template**: `warm-lt`, Amazon Linux 2023, `t3.micro`, `web-sg`.
4. **Advanced details:** Instance profile `warm-ec2-rolle`, Metadata version **V2 only**, User Data von oben → **Create launch template**.
5. EC2 → **Auto Scaling Groups** → **Create Auto Scaling group**: `warm-asg`, `warm-lt`, beide öffentlichen Subnetze, Desired `0`, Min `0`, Max `3`.
6. Gruppe → Tab **Instance management** → **Create lifecycle hook**: Name `setup-fertig`, **Instance launch**, Heartbeat timeout `600`, Default result **ABANDON** → **Create**.
7. Gleicher Tab → **Warm pool** → **Create warm pool**: State **Stopped**, Minimum size `0`, **Default specification** → **Create**.
8. Tab **Details** → **Group details** → **Edit**: Desired `1` → **Update**.

## Schritte mit der CLI
Zuerst die drei Dateien von oben speichern.
```bash
# Rolle und Instance Profile
aws iam create-role --role-name warm-ec2-rolle \
  --assume-role-policy-document file://trust-ec2.json
aws iam put-role-policy --role-name warm-ec2-rolle \
  --policy-name warm-policy --policy-document file://warm-policy.json
aws iam create-instance-profile --instance-profile-name warm-ec2-rolle
aws iam add-role-to-instance-profile \
  --instance-profile-name warm-ec2-rolle --role-name warm-ec2-rolle

# Launch Template
PUB_A=$(aws ec2 describe-subnets --filters Name=tag:Name,Values=firma-public-a \
  --query 'Subnets[0].SubnetId' --output text)
PUB_B=$(aws ec2 describe-subnets --filters Name=tag:Name,Values=firma-public-b \
  --query 'Subnets[0].SubnetId' --output text)
WEB_SG=$(aws ec2 describe-security-groups --filters Name=group-name,Values=web-sg \
  --query 'SecurityGroups[0].GroupId' --output text)
AMI_ID=$(aws ssm get-parameter \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --query Parameter.Value --output text)
cat > warm-lt.json <<EOF
{
  "ImageId": "$AMI_ID",
  "InstanceType": "t3.micro",
  "IamInstanceProfile": { "Name": "warm-ec2-rolle" },
  "SecurityGroupIds": ["$WEB_SG"],
  "MetadataOptions": { "HttpTokens": "required" },
  "UserData": "$(base64 -w0 userdata-warm.sh)"
}
EOF
aws ec2 create-launch-template --launch-template-name warm-lt \
  --launch-template-data file://warm-lt.json
sleep 15   # neues Instance Profile braucht einen Moment

# Gruppe gleich mit Hook anlegen
aws autoscaling create-auto-scaling-group --auto-scaling-group-name warm-asg \
  --launch-template 'LaunchTemplateName=warm-lt,Version=$Latest' \
  --min-size 0 --max-size 3 --desired-capacity 1 \
  --vpc-zone-identifier "$PUB_A,$PUB_B" \
  --lifecycle-hook-specification-list 'LifecycleHookName=setup-fertig,LifecycleTransition=autoscaling:EC2_INSTANCE_LAUNCHING,HeartbeatTimeout=600,DefaultResult=ABANDON'

# Warm Pool, Grösse = Max minus Desired, hier 2
aws autoscaling put-warm-pool --auto-scaling-group-name warm-asg --pool-state Stopped
```

## Prüfen, ob es geht
```bash
aws autoscaling describe-warm-pool --auto-scaling-group-name warm-asg \
  --query 'Instances[].[InstanceId,LifecycleState]' --output text
```
Erwartet nach einigen Minuten: 2 Instanzen mit `Warmed:Stopped`. Dann hochskalieren:
```bash
aws autoscaling set-desired-capacity --auto-scaling-group-name warm-asg --desired-capacity 2
# Mehrmals aufrufen
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names warm-asg \
  --query 'AutoScalingGroups[0].Instances[].[InstanceId,LifecycleState]' --output text
```
Erwartet: Eine ID aus dem Pool wird `InService`.

## Typische Fehler
- Hängt in `Warmed:Pending:Wait` → Konto und Gruppenname in der Policy, Hook-Name im Skript prüfen.
- Hängt beim Hochskalieren in `Pending:Wait` → `fertig.sh` fehlt in `per-boot` oder ist nicht ausführbar.
- Pool bleibt leer → Max muss grösser als Desired sein.
- Webserver fehlt trotz `InService` → Hook fehlt, die Instanz wurde mitten im Setup gestoppt.

## Aufräumen
Gestoppte Instanzen kosten weiter ihre EBS-Volumes. `--force-delete` löscht auch den Warm Pool.
```bash
aws autoscaling delete-auto-scaling-group --auto-scaling-group-name warm-asg --force-delete
# Wiederholen, bis die Ausgabe leer ist
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names warm-asg \
  --query 'AutoScalingGroups[].Status' --output text
aws ec2 delete-launch-template --launch-template-name warm-lt
aws iam remove-role-from-instance-profile \
  --instance-profile-name warm-ec2-rolle --role-name warm-ec2-rolle
aws iam delete-instance-profile --instance-profile-name warm-ec2-rolle
aws iam delete-role-policy --role-name warm-ec2-rolle --policy-name warm-policy
aws iam delete-role --role-name warm-ec2-rolle
```
In der Konsole angelegt: Rolle `warm-ec2-rolle` löschen, dann Policy `warm-policy`.

## Mehr dazu
- [AWS: Warm Pools](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-warm-pools.html)
- [AWS: Lifecycle Hooks mit Warm Pool](https://docs.aws.amazon.com/autoscaling/ec2/userguide/warm-pool-instance-lifecycle.html)
- [cloud-init: Ordner per-boot](https://docs.cloud-init.io/en/latest/reference/modules.html)
- [Lifecycle Hook beim Starten](lifecycle-hook-beim-starten.md)
