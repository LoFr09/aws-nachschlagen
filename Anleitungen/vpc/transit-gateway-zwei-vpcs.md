[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Zwei VPCs mit einem Transit Gateway verbinden

**Dienst:** VPC · **Stichwörter:** vpc, transit gateway, tgw, attachment, vpc verbinden, hub, route table, propagation, association, tgw-attach, incorrectstate, create-transit-gateway, create-transit-gateway-vpc-attachment

## Ziel
Instanzen in `vpc-a` (`10.0.0.0/16`) und `vpc-b` (`10.1.0.0/16`) erreichen sich über private IPs.

Bei nur zwei VPCs ist [VPC Peering](vpc-peering-einrichten.md) einfacher. Transit Gateway lohnt sich ab mehreren VPCs oder wenn die Aufgabe es verlangt.

**Kosten:** jedes Attachment kostet pro Stunde, dazu der Datenverkehr. Nach der Übung löschen.

## Voraussetzungen
- Zwei VPCs in derselben Region. Die CIDR-Blöcke dürfen sich nicht überlappen.
- In jeder VPC ein Subnetz und eine Testinstanz.

## Schritte in der Konsole
1. VPC → **Transit gateways** → **Create transit gateway** → Name `firma-tgw`. Default route table association und propagation angekreuzt lassen → **Create transit gateway**.
2. Warten, bis der Status **Available** ist.
3. **Transit gateway attachments** → **Create transit gateway attachment** → Transit Gateway `firma-tgw`, Typ **VPC**, VPC `vpc-a`, pro AZ ein Subnetz → **Create transit gateway attachment**.
4. Dasselbe für `vpc-b`. Warten, bis beide **Available** sind.
5. **Route tables** → Tabelle von `vpc-a` → **Edit routes** → **Add route** → `10.1.0.0/16`, Target **Transit Gateway** → `firma-tgw` → **Save changes**.
6. Tabelle von `vpc-b` → dasselbe mit `10.0.0.0/16` → **Save changes**.
7. Security Group der Instanz in `vpc-b` → **Edit inbound rules** → **Add rule** → **All ICMP - IPv4**, Source `10.0.0.0/16` → **Save rules**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1

# 1. Deine Werte eintragen
VPC_A=vpc-0aaaaaaaaaaaaaaaa
VPC_B=vpc-0bbbbbbbbbbbbbbbb
SUBNET_A=subnet-0aaaaaaaaaaaaaaaa    # Subnetz der Testinstanz in vpc-a
SUBNET_B=subnet-0bbbbbbbbbbbbbbbb
RT_A=rtb-0aaaaaaaaaaaaaaaa           # Route Table dieses Subnetzes
RT_B=rtb-0bbbbbbbbbbbbbbbb
SG_B=sg-0bbbbbbbbbbbbbbbb            # Security Group der Instanz in vpc-b

# 2. Transit Gateway anlegen und warten
TGW_ID=$(aws ec2 create-transit-gateway --description firma-tgw \
  --query TransitGateway.TransitGatewayId --output text)
until [ "$(aws ec2 describe-transit-gateways --transit-gateway-ids $TGW_ID \
  --query 'TransitGateways[0].State' --output text)" = "available" ]; do sleep 15; done

# 3. Beide VPCs anhängen und warten
ATT_A=$(aws ec2 create-transit-gateway-vpc-attachment --transit-gateway-id $TGW_ID \
  --vpc-id $VPC_A --subnet-ids $SUBNET_A \
  --query TransitGatewayVpcAttachment.TransitGatewayAttachmentId --output text)
ATT_B=$(aws ec2 create-transit-gateway-vpc-attachment --transit-gateway-id $TGW_ID \
  --vpc-id $VPC_B --subnet-ids $SUBNET_B \
  --query TransitGatewayVpcAttachment.TransitGatewayAttachmentId --output text)
for ATT in $ATT_A $ATT_B; do
  until [ "$(aws ec2 describe-transit-gateway-vpc-attachments --transit-gateway-attachment-ids $ATT \
    --query 'TransitGatewayVpcAttachments[0].State' --output text)" = "available" ]; do sleep 10; done
done

# 4. Routen in beiden VPCs, Hin- und Rückweg
aws ec2 create-route --route-table-id $RT_A \
  --destination-cidr-block 10.1.0.0/16 --transit-gateway-id $TGW_ID
aws ec2 create-route --route-table-id $RT_B \
  --destination-cidr-block 10.0.0.0/16 --transit-gateway-id $TGW_ID

# 5. Ping aus vpc-a erlauben
aws ec2 authorize-security-group-ingress --group-id $SG_B \
  --protocol icmp --port -1 --cidr 10.0.0.0/16
```

## Prüfen, ob es geht
```bash
TGW_RT=$(aws ec2 describe-transit-gateways --transit-gateway-ids $TGW_ID \
  --query 'TransitGateways[0].Options.AssociationDefaultRouteTableId' --output text)
aws ec2 search-transit-gateway-routes --transit-gateway-route-table-id $TGW_RT \
  --filters Name=type,Values=propagated \
  --query 'Routes[].[DestinationCidrBlock,State]' --output table
```
Erwartet: `10.0.0.0/16` und `10.1.0.0/16`, beide `active`.

Auf der Instanz in `vpc-a`: `ping -c 3` auf die private IP der Instanz in `vpc-b` → 3 Antworten.

## Typische Fehler
- `IncorrectState` beim Attachment → Transit Gateway ist noch nicht `available`.
- Ping geht nicht → Route in einer der beiden VPCs fehlt. Es braucht beide Richtungen.
- Nur manche Instanzen erreichbar → in deren AZ fehlt ein Subnetz im Attachment.
- Route von `vpc-b` erscheint nicht im Transit Gateway → CIDR-Blöcke überlappen.
- Private Hosted Zone löst in der anderen VPC nicht auf → Transit Gateway überträgt keine privaten Zonen. Zone mit beiden VPCs verknüpfen: [Private Zone in mehreren VPCs](../route53/private-hosted-zone-mehrere-vpcs.md).

## Aufräumen
```bash
aws ec2 revoke-security-group-ingress --group-id $SG_B --protocol icmp --port -1 --cidr 10.0.0.0/16
aws ec2 delete-route --route-table-id $RT_A --destination-cidr-block 10.1.0.0/16
aws ec2 delete-route --route-table-id $RT_B --destination-cidr-block 10.0.0.0/16
for ATT in $ATT_A $ATT_B; do
  aws ec2 delete-transit-gateway-vpc-attachment --transit-gateway-attachment-id $ATT
done
for ATT in $ATT_A $ATT_B; do
  while [ "$(aws ec2 describe-transit-gateway-vpc-attachments --transit-gateway-attachment-ids $ATT \
    --query 'TransitGatewayVpcAttachments[0].State' --output text)" = "deleting" ]; do sleep 10; done
done
aws ec2 delete-transit-gateway --transit-gateway-id $TGW_ID
```

## Mehr dazu
- AWS: [Transit Gateway in der Konsole anlegen](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-getting-started-console.html)
- AWS: [VPC Attachments](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-vpc-attachments.html)
- [Reachability Analyzer](reachability-analyzer-verwenden.md)
