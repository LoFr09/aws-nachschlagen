[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Bastion Host einrichten (SSH-Sprung in private Subnetze)

**Dienst:** VPC · **Stichwörter:** vpc, bastion, bastion host, jump host, sprungserver, ssh, proxyjump, privates subnetz, private instanz, key pair, security group, port 22, permission denied publickey, connection timed out

## Ziel
Ein kleiner Linux-Server im öffentlichen Subnetz nimmt SSH nur von deiner IP an. Über ihn erreichst du Instanzen im privaten Subnetz.

Verlangt die Aufgabe nicht ausdrücklich einen Bastion Host, nimm [Session Manager](../ssm/session-manager-statt-ssh.md). Der braucht kein offenes SSH.

## Voraussetzungen
- VPC `firma-vpc` mit öffentlichem Subnetz `firma-public-a` und privatem Subnetz `firma-private-a`: [Eigene VPC anlegen](eigene-vpc-mit-subnetzen-anlegen.md).
- Die CLI-Befehle auf deinem eigenen PC ausführen, nicht in der CloudShell. Sonst wird die IP der CloudShell freigegeben.

## Schritte in der Konsole
1. EC2 → **Key Pairs** → **Create key pair** → Name `bastion-key`, Typ **ED25519**, Format **.pem**.
2. EC2 → **Security Groups** → **Create security group** → Name `bastion-sg`, VPC `firma-vpc`.
3. Inbound rule: Type **SSH**, Source **My IP** → **Create security group**.
4. Nochmals **Create security group** → Name `privat-sg`, VPC `firma-vpc`.
5. Inbound rule: Type **SSH**, Source **Custom** → `bastion-sg` → **Create security group**.
6. EC2 → **Launch instance** → Name `bastion`, Amazon Linux 2023, Key `bastion-key`.
7. Network settings → **Edit** → Subnetz `firma-public-a`, **Auto-assign public IP: Enable**, Security Group `bastion-sg` → **Launch instance**.
8. Nochmals **Launch instance** → Name `privat-1`, Key `bastion-key`, Subnetz `firma-private-a`, **Auto-assign public IP: Disable**, Security Group `privat-sg` → **Launch instance**.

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
MY_IP=$(curl -s https://checkip.amazonaws.com)
echo $VPC_ID $PUB_A $PRIV_A $MY_IP

# 2. Key Pair
mkdir -p ~/.ssh
aws ec2 create-key-pair --key-name bastion-key --key-type ed25519 \
  --query KeyMaterial --output text > ~/.ssh/bastion-key.pem
chmod 400 ~/.ssh/bastion-key.pem

# 3. Security Groups
SG_BASTION=$(aws ec2 create-security-group --group-name bastion-sg --vpc-id $VPC_ID \
  --description "SSH von meiner IP" --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $SG_BASTION \
  --protocol tcp --port 22 --cidr $MY_IP/32
SG_PRIVAT=$(aws ec2 create-security-group --group-name privat-sg --vpc-id $VPC_ID \
  --description "SSH nur vom Bastion" --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $SG_PRIVAT \
  --protocol tcp --port 22 --source-group $SG_BASTION

# 4. Instanzen starten
AMI=resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64
BASTION=$(aws ec2 run-instances --image-id $AMI --instance-type t3.micro \
  --key-name bastion-key --subnet-id $PUB_A --security-group-ids $SG_BASTION \
  --associate-public-ip-address --metadata-options HttpTokens=required \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=bastion}]' \
  --query 'Instances[0].InstanceId' --output text)
PRIVAT=$(aws ec2 run-instances --image-id $AMI --instance-type t3.micro \
  --key-name bastion-key --subnet-id $PRIV_A --security-group-ids $SG_PRIVAT \
  --no-associate-public-ip-address --metadata-options HttpTokens=required \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=privat-1}]' \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-status-ok --instance-ids $BASTION $PRIVAT

# 5. Adressen holen
BASTION_IP=$(aws ec2 describe-instances --instance-ids $BASTION \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
PRIVAT_IP=$(aws ec2 describe-instances --instance-ids $PRIVAT \
  --query 'Reservations[0].Instances[0].PrivateIpAddress' --output text)
```

## Prüfen, ob es geht
```bash
# Key in den Agent laden, damit er für beide Server gilt
eval "$(ssh-agent)"
ssh-add ~/.ssh/bastion-key.pem
ssh -J ec2-user@$BASTION_IP ec2-user@$PRIVAT_IP hostname
```
Erwartet: der Hostname der privaten Instanz (`ip-10-0-11-….`).

## Typische Fehler
- `Connection timed out` zum Bastion → deine IP hat gewechselt, oder dem Subnetz fehlt die Route zum Internet Gateway.
- `Connection timed out` zur privaten Instanz → `privat-sg` erlaubt Port 22 nicht von `bastion-sg`.
- `Permission denied (publickey)` → `ssh-add` fehlt, falscher Key oder falscher Benutzer (Amazon Linux: `ec2-user`).
- `UNPROTECTED PRIVATE KEY FILE` → `chmod 400` auf die Key-Datei.
- `Permission denied` trotz richtigem Key mit `ssh -i … -J …` → `-i` gilt nur für das Ziel, nicht für den Bastion. Agent benutzen wie oben.

## Aufräumen
```bash
aws ec2 terminate-instances --instance-ids $BASTION $PRIVAT
aws ec2 wait instance-terminated --instance-ids $BASTION $PRIVAT
aws ec2 delete-security-group --group-id $SG_PRIVAT    # zuerst, sie verweist auf bastion-sg
aws ec2 delete-security-group --group-id $SG_BASTION
aws ec2 delete-key-pair --key-name bastion-key
rm -f ~/.ssh/bastion-key.pem
```

## Mehr dazu
- AWS: [Mit SSH verbinden](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-ssh.html)
- AWS: [EC2 Instance Connect Endpoint](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-with-ec2-instance-connect-endpoint.html) (Zugang ohne Bastion Host)
- [Security Groups mit SG-Referenz](security-groups-mit-sg-referenz.md)
- [Instanz nicht erreichbar](fehlersuche-instanz-nicht-erreichbar.md)
