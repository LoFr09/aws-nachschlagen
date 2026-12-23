[Startseite](../../README.md) · [EC2 Auto Scaling](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Auto Scaling Group ohne Load Balancer

**Dienst:** EC2 Auto Scaling · **Stichwörter:** auto scaling group, asg, ohne load balancer, worker, selbstheilung, feste anzahl, health check ec2, create-auto-scaling-group, launch template, min max desired

## Ziel
Die Gruppe `worker-asg` hält immer 2 Instanzen am Laufen und ersetzt ausgefallene. Passt für Worker (Server, die ihre Arbeit selbst holen, z. B. aus SQS).

## Voraussetzungen
- VPC mit `firma-private-a` und `firma-private-b`: [../vpc/eigene-vpc-mit-subnetzen-anlegen.md](../vpc/eigene-vpc-mit-subnetzen-anlegen.md). Braucht der Worker Internet: [NAT Gateway](../vpc/nat-gateway-fuer-private-subnetze.md).
- Instance Profile `web-ec2-rolle` mit `AmazonSSMManagedInstanceCore`: [../iam/rolle-fuer-ec2-mit-instance-profile.md](../iam/rolle-fuer-ec2-mit-instance-profile.md)

## Schritte in der Konsole
1. EC2 → **Security Groups** → **Create security group**: `worker-sg`, `firma-vpc`, keine eingehende Regel.
2. EC2 → **Launch Templates** → **Create launch template**: `worker-lt`, Amazon Linux 2023, `t3.micro`, kein Key Pair, `worker-sg`.
3. **Advanced details:** Instance profile `web-ec2-rolle`, Metadata version **V2 only** → **Create launch template**.
4. EC2 → **Auto Scaling Groups** → **Create Auto Scaling group**: Name `worker-asg`, Template `worker-lt` → **Next**.
5. `firma-vpc`, beide privaten Subnetze → **Next**.
6. **No load balancer** → **Next**.
7. Desired `2`, Min `2`, Max `4`, **No scaling policies** → **Next** → **Next**.
8. Tag `Name` = `worker-asg` → **Next** → **Create Auto Scaling group**.

## Schritte mit der CLI
```bash
VPC_ID=$(aws ec2 describe-vpcs --filters Name=tag:Name,Values=firma-vpc \
  --query 'Vpcs[0].VpcId' --output text)
PRIV_A=$(aws ec2 describe-subnets --filters Name=tag:Name,Values=firma-private-a \
  --query 'Subnets[0].SubnetId' --output text)
PRIV_B=$(aws ec2 describe-subnets --filters Name=tag:Name,Values=firma-private-b \
  --query 'Subnets[0].SubnetId' --output text)
AMI_ID=$(aws ssm get-parameter \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --query Parameter.Value --output text)

# Security Group ohne eingehende Regel
WORKER_SG=$(aws ec2 create-security-group --group-name worker-sg \
  --description "Worker, nichts eingehend" --vpc-id "$VPC_ID" --query GroupId --output text)

# Launch Template
cat > worker-lt.json <<EOF
{
  "ImageId": "$AMI_ID",
  "InstanceType": "t3.micro",
  "IamInstanceProfile": { "Name": "web-ec2-rolle" },
  "SecurityGroupIds": ["$WORKER_SG"],
  "MetadataOptions": { "HttpTokens": "required" }
}
EOF
aws ec2 create-launch-template --launch-template-name worker-lt \
  --launch-template-data file://worker-lt.json

# Gruppe ohne Load Balancer
aws autoscaling create-auto-scaling-group --auto-scaling-group-name worker-asg \
  --launch-template 'LaunchTemplateName=worker-lt,Version=$Latest' \
  --min-size 2 --max-size 4 --desired-capacity 2 \
  --vpc-zone-identifier "$PRIV_A,$PRIV_B" \
  --health-check-type EC2 --health-check-grace-period 60 \
  --tags Key=Name,Value=worker-asg,PropagateAtLaunch=true
```

## Prüfen, ob es geht
```bash
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names worker-asg \
  --query 'AutoScalingGroups[0].Instances[].[InstanceId,AvailabilityZone,LifecycleState,HealthStatus]' --output text
```
Erwartet: 2 Instanzen `InService` und `Healthy` in zwei AZs.

Selbstheilung testen:
```bash
EINE_ID=$(aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names worker-asg \
  --query 'AutoScalingGroups[0].Instances[0].InstanceId' --output text)
aws ec2 terminate-instances --instance-ids "$EINE_ID"
```
Erwartet: Nach einigen Minuten laufen wieder 2 Instanzen, eine mit neuer ID.

## Typische Fehler
- Keine Instanz startet → Meldung im Tab **Activity** lesen: [fehlersuche-instanzen-starten-nicht.md](fehlersuche-instanzen-starten-nicht.md).
- User Data scheitert → privates Subnetz braucht ein NAT Gateway.
- Programm abgestürzt, Instanz bleibt → der Health Check sieht nur die Maschine, selbst melden: `aws autoscaling set-instance-health --instance-id ID --health-status Unhealthy`.
- Beendete Instanz kommt immer wieder → so gewollt, Desired und Min senken.

## Aufräumen
Die Instanzen kosten, solange die Gruppe existiert.
```bash
aws autoscaling delete-auto-scaling-group --auto-scaling-group-name worker-asg --force-delete
# Wiederholen, bis die Ausgabe leer ist
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names worker-asg \
  --query 'AutoScalingGroups[].Status' --output text
aws ec2 delete-launch-template --launch-template-name worker-lt
aws ec2 delete-security-group --group-id "$WORKER_SG"
```

## Mehr dazu
- [AWS: Gruppe mit Launch Template anlegen](https://docs.aws.amazon.com/autoscaling/ec2/userguide/create-asg-launch-template.html)
- [AWS: Health Checks](https://docs.aws.amazon.com/autoscaling/ec2/userguide/health-checks-overview.html)
- [Nach Queue-Länge skalieren](skalierung-nach-queue-laenge.md)
