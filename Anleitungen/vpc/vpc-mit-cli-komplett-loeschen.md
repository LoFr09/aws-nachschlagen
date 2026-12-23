[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# VPC mit der CLI komplett löschen

**Dienst:** VPC · **Stichwörter:** vpc, löschen, aufräumen, delete-vpc, dependencyviolation, has dependencies and cannot be deleted, netzwerkkarte, eni, subnet, route table, internet gateway, skript, cleanup

## Ziel
Eine Übungs-VPC mit allem darin löschen, ohne `DependencyViolation`.

**Achtung:** nicht umkehrbar. Zuerst nur Block 1 ausführen und lesen, dann erst Block 2. Nie die Default-VPC nehmen.

## Voraussetzungen
Diese Dinge löscht das Skript nicht. Vorher von Hand entfernen:
- Auto Scaling Groups (starten sonst neue Instanzen): [ASG](../auto-scaling/asg-mit-launch-template-hinter-alb.md)
- Load Balancer und Target Groups: [ALB](../elb/alb-mit-target-group-anlegen.md)
- RDS-Datenbanken, ECS-Services, EKS-Cluster, EFS-Mount-Targets, Lambda-Funktionen in der VPC
- Transit Gateway Attachments: [Transit Gateway](transit-gateway-zwei-vpcs.md)

## Schritte in der Konsole
1. VPC → **Your VPCs** → **VPC ID** der Übungs-VPC notieren. In den nächsten Schritten nur löschen, was diese ID zeigt.
2. EC2 → **Instances** → Instanzen dieser VPC markieren → **Instance state** → **Terminate instance** → bestätigen.
3. VPC → **NAT gateways** → **Actions** → **Delete NAT gateway** → `delete` eintippen → **Delete**. Warten, bis **Deleted** steht.
4. VPC → **Endpoints** → Interface Endpoints markieren → **Actions** → **Delete VPC endpoints** → `delete` eintippen → **Delete**.
5. VPC → **Elastic IPs** → Adressen der gelöschten NAT Gateways und Instanzen → **Actions** → **Release Elastic IP addresses** → **Release**.
6. **Your VPCs** → VPC wählen → **Actions** → **Delete VPC**. Zeigt AWS noch Ressourcen an: diese löschen und wiederholen.
7. `delete` eintippen → **Delete**. Subnetze, Route Tables, Security Groups, NACLs, Internet Gateway und Gateway Endpoints gehen mit.

## Schritte mit der CLI
**Block 1: ansehen, löscht nichts**
```bash
export AWS_REGION=eu-central-1

# 1. Richtige VPC wählen und Inhalt ansehen
aws ec2 describe-vpcs --query 'Vpcs[].[VpcId,CidrBlock,IsDefault,Tags[?Key==`Name`]|[0].Value]' --output table
WEG_VPC=vpc-0123456789abcdef0    # deine VPC eintragen

# Sperre: Default-VPC, leere oder falsche ID wird zu STOPP, damit findet Block 2 nichts
[ "$(aws ec2 describe-vpcs --vpc-ids "$WEG_VPC" --query 'Vpcs[0].IsDefault' --output text)" = "False" ] || WEG_VPC=STOPP
F="Name=vpc-id,Values=$WEG_VPC"
aws ec2 describe-vpcs --filters "$F" --query 'Vpcs[].[VpcId,CidrBlock,Tags[?Key==`Name`]|[0].Value]' --output table
aws ec2 describe-instances --filters "$F" \
  --query 'Reservations[].Instances[].[InstanceId,State.Name,Tags[?Key==`Name`]|[0].Value]' --output table
aws ec2 describe-network-interfaces --filters "$F" \
  --query 'NetworkInterfaces[].[NetworkInterfaceId,InterfaceType,Status,Description]' --output table
echo "Gelöscht wird: $WEG_VPC"
```
Weiter nur, wenn Name, Instanzen und Netzwerkkarten zur Übung gehören. Steht `STOPP` da, ist die ID falsch oder es ist die Default-VPC.

**Block 2: löschen**, im selben Terminal
```bash
F="Name=vpc-id,Values=${WEG_VPC:-STOPP}"

# 2. Instanzen beenden
INST=$(aws ec2 describe-instances --filters "$F" Name=instance-state-name,Values=pending,running,stopping,stopped \
  --query 'Reservations[].Instances[].InstanceId' --output text)
if [ -n "$INST" ]; then
  aws ec2 terminate-instances --instance-ids $INST
  aws ec2 wait instance-terminated --instance-ids $INST
fi

# 3. NAT Gateways löschen, danach ihre Elastic IPs freigeben
for N in $(aws ec2 describe-nat-gateways --filter "$F" Name=state,Values=pending,available \
  --query 'NatGateways[].NatGatewayId' --output text); do
  EIPS=$(aws ec2 describe-nat-gateways --nat-gateway-ids $N \
    --query 'NatGateways[0].NatGatewayAddresses[].AllocationId' --output text)
  aws ec2 delete-nat-gateway --nat-gateway-id $N
  aws ec2 wait nat-gateway-deleted --nat-gateway-ids $N
  for E in $EIPS; do aws ec2 release-address --allocation-id $E; done
done

# 4. Endpoints und Peerings
EP=$(aws ec2 describe-vpc-endpoints --filters "$F" --query 'VpcEndpoints[].VpcEndpointId' --output text)
if [ -n "$EP" ]; then aws ec2 delete-vpc-endpoints --vpc-endpoint-ids $EP; fi
for SEITE in requester accepter; do
  for P in $(aws ec2 describe-vpc-peering-connections \
    --filters Name=$SEITE-vpc-info.vpc-id,Values=$WEG_VPC Name=status-code,Values=active,pending-acceptance \
    --query 'VpcPeeringConnections[].VpcPeeringConnectionId' --output text); do
    aws ec2 delete-vpc-peering-connection --vpc-peering-connection-id $P
  done
done

# 5. Warten, bis keine Netzwerkkarte mehr da ist (Abbruch mit Ctrl+C)
while [ -n "$(aws ec2 describe-network-interfaces --filters "$F" \
  --query 'NetworkInterfaces[].NetworkInterfaceId' --output text)" ]; do echo "warte ..."; sleep 10; done

# 6. Security Groups: zuerst alle Regeln leeren, dann löschen
SGS=$(aws ec2 describe-security-groups --filters "$F" \
  --query 'SecurityGroups[?GroupName!=`default`].GroupId' --output text)
for S in $SGS; do
  EIN=$(aws ec2 describe-security-group-rules --filters Name=group-id,Values=$S \
    --query 'SecurityGroupRules[?!IsEgress].SecurityGroupRuleId' --output text)
  AUS=$(aws ec2 describe-security-group-rules --filters Name=group-id,Values=$S \
    --query 'SecurityGroupRules[?IsEgress].SecurityGroupRuleId' --output text)
  if [ -n "$EIN" ]; then aws ec2 revoke-security-group-ingress --group-id $S --security-group-rule-ids $EIN; fi
  if [ -n "$AUS" ]; then aws ec2 revoke-security-group-egress --group-id $S --security-group-rule-ids $AUS; fi
done
for S in $SGS; do aws ec2 delete-security-group --group-id $S; done

# 7. Subnetze, dann eigene NACLs und Route Tables
for S in $(aws ec2 describe-subnets --filters "$F" --query 'Subnets[].SubnetId' --output text); do
  aws ec2 delete-subnet --subnet-id $S
done
for A in $(aws ec2 describe-network-acls --filters "$F" \
  --query 'NetworkAcls[?!IsDefault].NetworkAclId' --output text); do
  aws ec2 delete-network-acl --network-acl-id $A
done
for R in $(aws ec2 describe-route-tables --filters "$F" \
  --query 'RouteTables[?!(Associations[?Main])].RouteTableId' --output text); do
  aws ec2 delete-route-table --route-table-id $R
done

# 8. Gateways, dann die VPC
for I in $(aws ec2 describe-internet-gateways --filters Name=attachment.vpc-id,Values=$WEG_VPC \
  --query 'InternetGateways[].InternetGatewayId' --output text); do
  aws ec2 detach-internet-gateway --internet-gateway-id $I --vpc-id $WEG_VPC
  aws ec2 delete-internet-gateway --internet-gateway-id $I
done
for E in $(aws ec2 describe-egress-only-internet-gateways \
  --query "EgressOnlyInternetGateways[?Attachments[0].VpcId=='$WEG_VPC'].EgressOnlyInternetGatewayId" --output text); do
  aws ec2 delete-egress-only-internet-gateway --egress-only-internet-gateway-id $E
done
aws ec2 delete-vpc --vpc-id $WEG_VPC
```
Default-SG, Main Route Table und Default-NACL verschwinden mit der VPC.

## Prüfen, ob es geht
```bash
aws ec2 describe-vpcs --vpc-ids $WEG_VPC
```
Erwartet: `InvalidVpcID.NotFound`.

## Typische Fehler
- Schritt 5 wartet ewig → die Tabelle aus Schritt 1 nochmals ansehen. **Description** nennt meist den Dienst, z. B. einen Load Balancer. Diesen löschen.
- Schritt 5 wartet, Karte hat **Status** `available` → sie hängt an nichts mehr. Mit `aws ec2 delete-network-interface --network-interface-id` löschen.
- `DependencyViolation` bei der Security Group → eine andere Gruppe verweist darauf, oder ein Dienst benutzt sie noch.
- `DependencyViolation` beim Lösen des Internet Gateways → noch eine öffentliche IP in Gebrauch.
- Instanzen kommen wieder → Auto Scaling Group zuerst löschen.

## Aufräumen
Elastic IPs ohne Verwendung kosten weiter. Kontrollieren:
```bash
aws ec2 describe-addresses --query 'Addresses[?AssociationId==null].[AllocationId,PublicIp]' --output table
```
Nur Adressen der Übung mit `aws ec2 release-address --allocation-id` freigeben.

## Mehr dazu
- AWS: [VPC löschen](https://docs.aws.amazon.com/vpc/latest/userguide/delete-vpc.html)
- [Eigene VPC anlegen](eigene-vpc-mit-subnetzen-anlegen.md)
