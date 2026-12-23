[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Lifecycle Hook: Instanz erst nach fertigem Setup in Betrieb nehmen

**Dienst:** EC2 Auto Scaling · **Stichwörter:** lifecycle hook, EC2_INSTANCE_LAUNCHING, Pending:Wait, complete-lifecycle-action, heartbeat timeout, CONTINUE, ABANDON, user data, put-lifecycle-hook, bootstrap

## Ziel
Neue Instanzen warten in `Pending:Wait`, bis ihr User-Data-Skript (Startskript) fertig ist. Scheitert das Setup, wird die Instanz ersetzt.

## Voraussetzungen
- VPC mit `firma-public-a` und `firma-public-b`, automatische öffentliche IP an: [../vpc/eigene-vpc-mit-subnetzen-anlegen.md](../vpc/eigene-vpc-mit-subnetzen-anlegen.md)
- Security Group `web-sg`: [../ec2/security-group-webserver-ohne-ssh.md](../ec2/security-group-webserver-ohne-ssh.md)

**Policy** für die Instanz-Rolle (`hook-policy.json`), Kontonummer anpassen:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "autoscaling:CompleteLifecycleAction",
      "Resource": "arn:aws:autoscaling:eu-central-1:111122223333:autoScalingGroup:*:autoScalingGroupName/hook-asg"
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
**User Data** (`userdata-hook.sh`):
```bash
#!/bin/bash
# Setup: klappt es, dann CONTINUE, sonst Instanz verwerfen
ERGEBNIS=ABANDON
dnf install -y httpd && systemctl enable --now httpd && ERGEBNIS=CONTINUE

# Eigene Instance-ID lesen
TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
ID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/instance-id)

# Hook abschliessen, mehrmals versuchen, falls er noch nicht wartet
for i in $(seq 30); do
  aws autoscaling complete-lifecycle-action --region eu-central-1 \
    --auto-scaling-group-name hook-asg --lifecycle-hook-name setup-fertig \
    --instance-id "$ID" --lifecycle-action-result "$ERGEBNIS" && break
  sleep 10
done
```

## Schritte in der Konsole
1. IAM → **Policies** → **Create policy** → **JSON**: Policy von oben, Name `hook-policy`.
2. IAM → **Roles** → **Create role** → **AWS service** → **EC2**: `hook-policy` anhängen, Name `hook-ec2-rolle`.
3. EC2 → **Launch Templates** → **Create launch template**: `hook-lt`, Amazon Linux 2023, `t3.micro`, `web-sg`.
4. **Advanced details:** Instance profile `hook-ec2-rolle`, Metadata version **V2 only**, User Data von oben → **Create launch template**.
5. EC2 → **Auto Scaling Groups** → **Create Auto Scaling group**: `hook-asg`, `hook-lt`, beide öffentlichen Subnetze, Desired `0`, Min `0`, Max `2`.
6. Gruppe → Tab **Instance management** → **Create lifecycle hook**: Name `setup-fertig`, **Instance launch**, Heartbeat timeout `600`, Default result **ABANDON** → **Create**.
7. Tab **Details** → **Group details** → **Edit**: Desired `1` → **Update**.

## Schritte mit der CLI
Zuerst die drei Dateien von oben speichern.
```bash
# Rolle und Instance Profile
aws iam create-role --role-name hook-ec2-rolle \
  --assume-role-policy-document file://trust-ec2.json
aws iam put-role-policy --role-name hook-ec2-rolle \
  --policy-name hook-policy --policy-document file://hook-policy.json
aws iam create-instance-profile --instance-profile-name hook-ec2-rolle
aws iam add-role-to-instance-profile \
  --instance-profile-name hook-ec2-rolle --role-name hook-ec2-rolle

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
cat > hook-lt.json <<EOF
{
  "ImageId": "$AMI_ID",
  "InstanceType": "t3.micro",
  "IamInstanceProfile": { "Name": "hook-ec2-rolle" },
  "SecurityGroupIds": ["$WEB_SG"],
  "MetadataOptions": { "HttpTokens": "required" },
  "UserData": "$(base64 -w0 userdata-hook.sh)"
}
EOF
aws ec2 create-launch-template --launch-template-name hook-lt \
  --launch-template-data file://hook-lt.json
sleep 15   # neues Instance Profile braucht einen Moment

# Gruppe gleich mit Hook anlegen
aws autoscaling create-auto-scaling-group --auto-scaling-group-name hook-asg \
  --launch-template 'LaunchTemplateName=hook-lt,Version=$Latest' \
  --min-size 0 --max-size 2 --desired-capacity 1 \
  --vpc-zone-identifier "$PUB_A,$PUB_B" \
  --lifecycle-hook-specification-list 'LifecycleHookName=setup-fertig,LifecycleTransition=autoscaling:EC2_INSTANCE_LAUNCHING,HeartbeatTimeout=600,DefaultResult=ABANDON'
```
Bei einer bestehenden Gruppe den Hook einzeln anlegen:
```bash
aws autoscaling put-lifecycle-hook --auto-scaling-group-name hook-asg \
  --lifecycle-hook-name setup-fertig \
  --lifecycle-transition autoscaling:EC2_INSTANCE_LAUNCHING \
  --heartbeat-timeout 600 --default-result ABANDON
```

## Prüfen, ob es geht
Mehrmals aufrufen:
```bash
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names hook-asg \
  --query 'AutoScalingGroups[0].Instances[].[InstanceId,LifecycleState]' --output text
```
Erwartet: zuerst `Pending:Wait`, nach dem Setup `InService`.

## Typische Fehler
- Bleibt in `Pending:Wait`, wird dann beendet → Konto und Gruppenname in der Policy, Hook-Name im Skript prüfen.
- Hook greift nicht → die Instanz lief schon vor dem Hook, neue Instanz starten.
- Instanzen werden endlos ersetzt → Setup scheitert, Log lesen: [User-Data-Fehler finden](../ec2/user-data-fehler-finden.md).
- Setup dauert länger als 10 Minuten → Heartbeat timeout erhöhen.

## Aufräumen
Die Instanz kostet, solange die Gruppe existiert.
```bash
aws autoscaling delete-auto-scaling-group --auto-scaling-group-name hook-asg --force-delete
# Wiederholen, bis die Ausgabe leer ist
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names hook-asg \
  --query 'AutoScalingGroups[].Status' --output text
aws ec2 delete-launch-template --launch-template-name hook-lt
aws iam remove-role-from-instance-profile \
  --instance-profile-name hook-ec2-rolle --role-name hook-ec2-rolle
aws iam delete-instance-profile --instance-profile-name hook-ec2-rolle
aws iam delete-role-policy --role-name hook-ec2-rolle --policy-name hook-policy
aws iam delete-role --role-name hook-ec2-rolle
```
In der Konsole angelegt: Rolle `hook-ec2-rolle` löschen, dann Policy `hook-policy`.

## Mehr dazu
- [AWS: Hook mit User Data abschliessen](https://docs.aws.amazon.com/autoscaling/ec2/userguide/tutorial-lifecycle-hook-instance-metadata.html)
- [AWS: Lifecycle Hook hinzufügen](https://docs.aws.amazon.com/autoscaling/ec2/userguide/adding-lifecycle-hooks.html)
- [Warm Pool](warm-pool.md)
