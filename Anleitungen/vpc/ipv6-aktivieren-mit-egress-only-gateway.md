[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# IPv6 in der VPC einschalten, privat mit Egress-only Internet Gateway

**Dienst:** VPC · **Stichwörter:** vpc, ipv6, dual stack, egress-only internet gateway, eigw, ::/0, /56, /64, ipv6 cidr, privates subnetz ipv6, create-egress-only-internet-gateway, associate-vpc-cidr-block, there are existing ipv6 routes

## Ziel
Die VPC bekommt IPv6. Das öffentliche Subnetz ist über IPv6 erreichbar. Das private Subnetz kommt über IPv6 nur hinaus, von aussen kommt niemand hinein.

## Voraussetzungen
VPC `firma-vpc` mit `firma-public-a`, `firma-private-a`, `firma-rt-public`, `firma-rt-private` und `firma-igw`: [Eigene VPC anlegen](eigene-vpc-mit-subnetzen-anlegen.md).

Das Egress-only Internet Gateway selbst kostet nichts, der Datenverkehr schon.

## Schritte in der Konsole
1. VPC → **Your VPCs** → `firma-vpc` → **Actions** → **Edit CIDRs** → **Add new IPv6 CIDR** → **Amazon-provided IPv6 CIDR block** → **Select CIDR** → **Close**.
2. **Subnets** → `firma-public-a` → **Actions** → **Edit IPv6 CIDRs** → **Add IPv6 CIDR** → einen `/64`-Block wählen → **Save**.
3. Dasselbe für `firma-private-a` mit einem anderen Block.
4. Bei beiden Subnetzen: **Actions** → **Edit subnet settings** → **Enable auto-assign IPv6 address** → **Save**. Neue Instanzen bekommen so eine IPv6-Adresse.
5. **Egress-only internet gateways** → **Create egress only internet gateway** → VPC `firma-vpc` → **Create egress only internet gateway**.
6. **Route tables** → `firma-rt-public` → **Edit routes** → **Add route** → `::/0`, Target **Internet Gateway** → **Save changes**.
7. **Route tables** → `firma-rt-private` → **Edit routes** → **Add route** → `::/0`, Target **Egress Only Internet Gateway** → **Save changes**.
8. Security Group des Webservers → **Edit inbound rules** → **Add rule** → **HTTP**, Source `::/0` → **Save rules**.
9. Bestehende Instanz: EC2 → Instanz → **Actions** → **Networking** → **Manage IP addresses** → bei IPv6 **Assign new IP address** → **Save**.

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
RT_PUB=$(aws ec2 describe-route-tables --filters Name=vpc-id,Values=$VPC_ID Name=tag:Name,Values=firma-rt-public \
  --query 'RouteTables[0].RouteTableId' --output text)
RT_PRIV=$(aws ec2 describe-route-tables --filters Name=vpc-id,Values=$VPC_ID Name=tag:Name,Values=firma-rt-private \
  --query 'RouteTables[0].RouteTableId' --output text)
IGW_ID=$(aws ec2 describe-internet-gateways --filters Name=attachment.vpc-id,Values=$VPC_ID \
  --query 'InternetGateways[0].InternetGatewayId' --output text)

# 2. IPv6-Block von Amazon an die VPC hängen
ASSOC6=$(aws ec2 associate-vpc-cidr-block --vpc-id $VPC_ID --amazon-provided-ipv6-cidr-block \
  --query Ipv6CidrBlockAssociation.AssociationId --output text)
until [ "$(aws ec2 describe-vpcs --vpc-ids $VPC_ID \
  --query "Vpcs[0].Ipv6CidrBlockAssociationSet[?AssociationId=='$ASSOC6']|[0].Ipv6CidrBlockState.State" \
  --output text)" = "associated" ]; do sleep 5; done
CIDR6=$(aws ec2 describe-vpcs --vpc-ids $VPC_ID \
  --query "Vpcs[0].Ipv6CidrBlockAssociationSet[?AssociationId=='$ASSOC6']|[0].Ipv6CidrBlock" --output text)
echo $CIDR6    # endet auf /56

# 3. Aus dem /56 je ein /64 pro Subnetz rechnen (Nummer 1 und 17)
netz6() { python3 -c "import ipaddress,sys; print(list(ipaddress.ip_network(sys.argv[1]).subnets(new_prefix=64))[int(sys.argv[2])])" $CIDR6 $1; }
aws ec2 associate-subnet-cidr-block --subnet-id $PUB_A --ipv6-cidr-block $(netz6 1)
aws ec2 associate-subnet-cidr-block --subnet-id $PRIV_A --ipv6-cidr-block $(netz6 17)
sleep 10

# 4. Neue Instanzen bekommen automatisch eine IPv6-Adresse
aws ec2 modify-subnet-attribute --subnet-id $PUB_A --assign-ipv6-address-on-creation
aws ec2 modify-subnet-attribute --subnet-id $PRIV_A --assign-ipv6-address-on-creation

# 5. Egress-only Internet Gateway
EIGW_ID=$(aws ec2 create-egress-only-internet-gateway --vpc-id $VPC_ID \
  --query EgressOnlyInternetGateway.EgressOnlyInternetGatewayId --output text)

# 6. Routen
aws ec2 create-route --route-table-id $RT_PUB \
  --destination-ipv6-cidr-block ::/0 --gateway-id $IGW_ID
aws ec2 create-route --route-table-id $RT_PRIV \
  --destination-ipv6-cidr-block ::/0 --egress-only-internet-gateway-id $EIGW_ID
```

Security Group eines Webservers für IPv6 öffnen und bestehender Instanz eine Adresse geben:
```bash
SG_WEB=sg-0123456789abcdef0     # deine Security Group
ENI_ID=eni-0123456789abcdef0    # Netzwerkkarte der Instanz
aws ec2 authorize-security-group-ingress --group-id $SG_WEB \
  --ip-permissions 'IpProtocol=tcp,FromPort=80,ToPort=80,Ipv6Ranges=[{CidrIpv6=::/0}]'
aws ec2 assign-ipv6-addresses --network-interface-id $ENI_ID --ipv6-address-count 1
```

## Prüfen, ob es geht
Testinstanz im privaten Subnetz:
```bash
cat > test6.sh <<'EOF'
#!/bin/bash
echo "IPV6-TEST: $(curl -6 -s -m 20 -o /dev/null -w '%{http_code}' https://www.google.com)" > /dev/console
EOF
TEST_INST=$(aws ec2 run-instances --instance-type t3.micro --subnet-id $PRIV_A \
  --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --user-data file://test6.sh --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-status-ok --instance-ids $TEST_INST
aws ec2 get-console-output --instance-id $TEST_INST --latest --output text | grep IPV6-TEST
```
Erwartet: `IPV6-TEST: 200` oder eine andere Zahl. Nur bei `000` geht IPv6 nicht hinaus.

## Typische Fehler
- `There are existing ipv6 routes with next hop as internet gateway` → alte `::/0`-Route zum Internet Gateway in der privaten Route Table zuerst löschen.
- Instanz hat keine IPv6-Adresse → sie lief schon vorher. Adresse von Hand zuweisen.
- Webserver über IPv6 nicht erreichbar → Security Group erlaubt nur `0.0.0.0/0`. `::/0` ist eine eigene Regel.
- IPv6 blockiert trotz Security Group → eigene Network ACL braucht zusätzlich Regeln für `::/0`.
- Subnetz nimmt den Block nicht an → er muss ein `/64` aus dem Block der VPC sein.

## Aufräumen
```bash
# Nur wenn oben SG_WEB und ENI_ID benutzt wurden
aws ec2 revoke-security-group-ingress --group-id $SG_WEB \
  --ip-permissions 'IpProtocol=tcp,FromPort=80,ToPort=80,Ipv6Ranges=[{CidrIpv6=::/0}]'
ADR6=$(aws ec2 describe-network-interfaces --network-interface-ids $ENI_ID \
  --query 'NetworkInterfaces[0].Ipv6Addresses[].Ipv6Address' --output text)
aws ec2 unassign-ipv6-addresses --network-interface-id $ENI_ID --ipv6-addresses $ADR6

# Immer
aws ec2 terminate-instances --instance-ids $TEST_INST
aws ec2 wait instance-terminated --instance-ids $TEST_INST
aws ec2 delete-route --route-table-id $RT_PRIV --destination-ipv6-cidr-block ::/0
aws ec2 delete-route --route-table-id $RT_PUB --destination-ipv6-cidr-block ::/0
aws ec2 delete-egress-only-internet-gateway --egress-only-internet-gateway-id $EIGW_ID
for S in $PUB_A $PRIV_A; do
  aws ec2 modify-subnet-attribute --subnet-id $S --no-assign-ipv6-address-on-creation
  ASSOC=$(aws ec2 describe-subnets --subnet-ids $S \
    --query "Subnets[0].Ipv6CidrBlockAssociationSet[?Ipv6CidrBlockState.State=='associated']|[0].AssociationId" --output text)
  aws ec2 disassociate-subnet-cidr-block --association-id $ASSOC
done
sleep 15
aws ec2 disassociate-vpc-cidr-block --association-id $ASSOC6
```
Meldet ein Subnetz einen Fehler, hat dort noch eine Instanz eine IPv6-Adresse.

## Mehr dazu
- AWS: [IPv6 für die VPC einrichten](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-migrate-ipv6-add.html)
- AWS: [Egress-only Internet Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/egress-only-internet-gateway.html)
- [Network ACL anlegen](network-acl-anlegen.md)
