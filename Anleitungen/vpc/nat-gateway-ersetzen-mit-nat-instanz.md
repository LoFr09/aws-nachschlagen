[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# NAT-Instanz statt NAT Gateway

**Dienst:** VPC · **Stichwörter:** vpc, nat, nat instance, nat-instanz, nat gateway ersetzen, source destination check, sourcedestcheck, iptables, masquerade, ip_forward, privates subnetz, internet, kosten sparen, modify-instance-attribute, replace-route

## Ziel
Eine EC2-Instanz im öffentlichen Subnetz macht NAT für das private Subnetz. Das spart die Kosten des NAT Gateways. Fällt die Instanz aus, ist das private Subnetz ohne Internet.

Ist nichts anderes verlangt, nimm das [NAT Gateway](nat-gateway-fuer-private-subnetze.md).

## Voraussetzungen
VPC `firma-vpc` (`10.0.0.0/16`) mit `firma-public-a`, `firma-private-a` und Route Table `firma-rt-private`: [Eigene VPC anlegen](eigene-vpc-mit-subnetzen-anlegen.md).

## Schritte in der Konsole
1. EC2 → **Security Groups** → **Create security group** → Name `nat-sg`, VPC `firma-vpc`.
2. Inbound rules: **HTTP** und **HTTPS**, Source `10.0.0.0/16`. Outbound so lassen → **Create security group**.
3. EC2 → **Launch instance** → Name `nat-instanz`, Amazon Linux 2023.
4. Network settings → **Edit** → Subnetz `firma-public-a`, **Auto-assign public IP: Enable**, Security Group `nat-sg`.
5. **Advanced details** → **User data**: Inhalt von `nat.sh` (siehe CLI, Schritt 2) einfügen → **Launch instance**.
6. Instanz wählen → **Actions** → **Networking** → **Change source/destination check** → **Stop** → **Save**.
7. VPC → **Route tables** → `firma-rt-private` → **Routes** → **Edit routes** → **Add route** (gibt es die Zeile schon: ändern) → `0.0.0.0/0`, Target **Instance** → `nat-instanz` → **Save changes**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1

# 1. IDs holen
VPC_ID=$(aws ec2 describe-vpcs --filters Name=tag:Name,Values=firma-vpc \
  --query 'Vpcs[0].VpcId' --output text)
PUB_A=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID Name=tag:Name,Values=firma-public-a \
  --query 'Subnets[0].SubnetId' --output text)
PRIV_A=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID Name=tag:Name,Values=firma-private-a \
  --query 'Subnets[0].SubnetId' --output text)
RT_PRIV=$(aws ec2 describe-route-tables --filters Name=vpc-id,Values=$VPC_ID Name=tag:Name,Values=firma-rt-private \
  --query 'RouteTables[0].RouteTableId' --output text)

# 2. User Data: Weiterleitung und NAT einschalten, beides bleibt nach einem Neustart
cat > nat.sh <<'EOF'
#!/bin/bash
dnf install -y iptables-services
systemctl enable --now iptables
echo "net.ipv4.ip_forward=1" > /etc/sysctl.d/custom-ip-forwarding.conf
sysctl -p /etc/sysctl.d/custom-ip-forwarding.conf
KARTE=$(ip route show default | awk '{print $5; exit}')
iptables -t nat -A POSTROUTING -o $KARTE -j MASQUERADE
iptables -F FORWARD
service iptables save
EOF

# 3. Security Group: nur aus der VPC
SG_NAT=$(aws ec2 create-security-group --group-name nat-sg --vpc-id $VPC_ID \
  --description "NAT fuer private Subnetze" --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $SG_NAT --protocol tcp --port 80 --cidr 10.0.0.0/16
aws ec2 authorize-security-group-ingress --group-id $SG_NAT --protocol tcp --port 443 --cidr 10.0.0.0/16

# 4. Instanz starten
AMI=resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64
NAT_INST=$(aws ec2 run-instances --image-id $AMI --instance-type t3.micro \
  --subnet-id $PUB_A --security-group-ids $SG_NAT --associate-public-ip-address \
  --metadata-options HttpTokens=required --user-data file://nat.sh \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=nat-instanz}]' \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-status-ok --instance-ids $NAT_INST

# 5. Source/Destination Check aus, sonst verwirft EC2 fremde Pakete
aws ec2 modify-instance-attribute --instance-id $NAT_INST --no-source-dest-check

# 6. Route. Gibt es 0.0.0.0/0 schon: replace-route statt create-route
aws ec2 create-route --route-table-id $RT_PRIV \
  --destination-cidr-block 0.0.0.0/0 --instance-id $NAT_INST
```

## Prüfen, ob es geht
Eine Testinstanz im privaten Subnetz fragt ihre Internet-Adresse ab und schreibt sie in die Konsole:
```bash
cat > test.sh <<'EOF'
#!/bin/bash
echo "NAT-TEST: $(curl -s -m 20 https://checkip.amazonaws.com)" > /dev/console
EOF
TEST_INST=$(aws ec2 run-instances --image-id $AMI --instance-type t3.micro \
  --subnet-id $PRIV_A --no-associate-public-ip-address --user-data file://test.sh \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-status-ok --instance-ids $TEST_INST
aws ec2 get-console-output --instance-id $TEST_INST --latest --output text | grep NAT-TEST
aws ec2 describe-instances --instance-ids $NAT_INST \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text
```
Erwartet: hinter `NAT-TEST:` steht dieselbe IP wie in der letzten Zeile.

## Typische Fehler
- Kein Internet, alles sieht richtig aus → Source/Destination Check ist noch an.
- `RouteAlreadyExists` → `aws ec2 replace-route` mit denselben Optionen.
- Route zeigt `blackhole` → NAT-Instanz ist gestoppt oder gelöscht.
- `ping` geht nicht, `curl` schon → `nat-sg` erlaubt nur Port 80 und 443. Für Ping zusätzlich ICMP aus `10.0.0.0/16` erlauben.
- User Data hat nicht gewirkt → auf der NAT-Instanz `/var/log/cloud-init-output.log` lesen.

## Aufräumen
Zeigte `0.0.0.0/0` vorher auf ein NAT Gateway: statt `delete-route` mit `replace-route … --nat-gateway-id` zurückstellen.
```bash
aws ec2 delete-route --route-table-id $RT_PRIV --destination-cidr-block 0.0.0.0/0
aws ec2 terminate-instances --instance-ids $TEST_INST $NAT_INST
aws ec2 wait instance-terminated --instance-ids $TEST_INST $NAT_INST
aws ec2 delete-security-group --group-id $SG_NAT
```

## Mehr dazu
- AWS: [NAT-Instanz einrichten](https://docs.aws.amazon.com/vpc/latest/userguide/work-with-nat-instances.html)
- [NAT Gateway für private Subnetze](nat-gateway-fuer-private-subnetze.md)
- [VPC Endpoints für S3 und SSM](vpc-endpoints-s3-und-ssm.md)
