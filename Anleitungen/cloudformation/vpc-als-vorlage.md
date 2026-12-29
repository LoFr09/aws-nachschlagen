[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# VPC mit öffentlichen und privaten Subnetzen als Vorlage

**Dienst:** CloudFormation, VPC · **Stichwörter:** vpc vorlage, template, subnetz, internet gateway, nat gateway, route table, zwei az, Fn::GetAZs, Fn::Cidr, yaml

## Ziel
Eine Vorlage baut ein eigenes Netz (VPC) mit 2 öffentlichen und 2 privaten Subnetzen in 2 Zonen. Ein NAT Gateway gibt privaten Subnetzen Internet und lässt sich ein- und ausschalten.

## Voraussetzungen
NAT Gateway und seine IP kosten laufend. Darum ist die Voreinstellung `nein`.

## Schritte in der Konsole
1. Als `vpc.yaml` speichern:
   ```yaml
   AWSTemplateFormatVersion: "2010-09-09"
   Description: VPC mit 2 oeffentlichen und 2 privaten Subnetzen
   Parameters:
     VpcCidr:
       Type: String
       Default: 10.0.0.0/16
     MitNat:
       Type: String
       Default: nein
       AllowedValues: [ja, nein]
   Conditions:
     NatAn: !Equals [!Ref MitNat, ja]
   Resources:
     Vpc:
       Type: AWS::EC2::VPC
       Properties:
         CidrBlock: !Ref VpcCidr
         EnableDnsSupport: true
         EnableDnsHostnames: true
         Tags: [{Key: Name, Value: !Sub "${AWS::StackName}-vpc"}]

     Igw:
       Type: AWS::EC2::InternetGateway
     IgwAnbindung:
       Type: AWS::EC2::VPCGatewayAttachment
       Properties:
         VpcId: !Ref Vpc
         InternetGatewayId: !Ref Igw

     PublicA:
       Type: AWS::EC2::Subnet
       Properties:
         VpcId: !Ref Vpc
         AvailabilityZone: !Select [0, !GetAZs ""]
         CidrBlock: !Select [0, !Cidr [!Ref VpcCidr, 4, 8]]
         MapPublicIpOnLaunch: true
         Tags: [{Key: Name, Value: !Sub "${AWS::StackName}-public-a"}]
     PublicB:
       Type: AWS::EC2::Subnet
       Properties:
         VpcId: !Ref Vpc
         AvailabilityZone: !Select [1, !GetAZs ""]
         CidrBlock: !Select [1, !Cidr [!Ref VpcCidr, 4, 8]]
         MapPublicIpOnLaunch: true
         Tags: [{Key: Name, Value: !Sub "${AWS::StackName}-public-b"}]
     PrivateA:
       Type: AWS::EC2::Subnet
       Properties:
         VpcId: !Ref Vpc
         AvailabilityZone: !Select [0, !GetAZs ""]
         CidrBlock: !Select [2, !Cidr [!Ref VpcCidr, 4, 8]]
         Tags: [{Key: Name, Value: !Sub "${AWS::StackName}-private-a"}]
     PrivateB:
       Type: AWS::EC2::Subnet
       Properties:
         VpcId: !Ref Vpc
         AvailabilityZone: !Select [1, !GetAZs ""]
         CidrBlock: !Select [3, !Cidr [!Ref VpcCidr, 4, 8]]
         Tags: [{Key: Name, Value: !Sub "${AWS::StackName}-private-b"}]

     PublicRt:
       Type: AWS::EC2::RouteTable
       Properties:
         VpcId: !Ref Vpc
     PublicRoute:
       Type: AWS::EC2::Route
       DependsOn: IgwAnbindung
       Properties:
         RouteTableId: !Ref PublicRt
         DestinationCidrBlock: 0.0.0.0/0
         GatewayId: !Ref Igw
     PublicAZuordnung:
       Type: AWS::EC2::SubnetRouteTableAssociation
       Properties:
         SubnetId: !Ref PublicA
         RouteTableId: !Ref PublicRt
     PublicBZuordnung:
       Type: AWS::EC2::SubnetRouteTableAssociation
       Properties:
         SubnetId: !Ref PublicB
         RouteTableId: !Ref PublicRt

     PrivateRt:
       Type: AWS::EC2::RouteTable
       Properties:
         VpcId: !Ref Vpc
     PrivateAZuordnung:
       Type: AWS::EC2::SubnetRouteTableAssociation
       Properties:
         SubnetId: !Ref PrivateA
         RouteTableId: !Ref PrivateRt
     PrivateBZuordnung:
       Type: AWS::EC2::SubnetRouteTableAssociation
       Properties:
         SubnetId: !Ref PrivateB
         RouteTableId: !Ref PrivateRt

     NatIp:
       Type: AWS::EC2::EIP
       Condition: NatAn
       DependsOn: IgwAnbindung
       Properties:
         Domain: vpc
     Nat:
       Type: AWS::EC2::NatGateway
       Condition: NatAn
       Properties:
         AllocationId: !GetAtt NatIp.AllocationId
         SubnetId: !Ref PublicA
     PrivateRoute:
       Type: AWS::EC2::Route
       Condition: NatAn
       Properties:
         RouteTableId: !Ref PrivateRt
         DestinationCidrBlock: 0.0.0.0/0
         NatGatewayId: !Ref Nat

   Outputs:
     VpcId:
       Value: !Ref Vpc
     PublicSubnets:
       Value: !Join [",", [!Ref PublicA, !Ref PublicB]]
     PrivateSubnets:
       Value: !Join [",", [!Ref PrivateA, !Ref PrivateB]]
   ```
2. CloudFormation → **Create stack** → **With new resources (standard)** → **Upload a template file** → `vpc.yaml` → **Next**.
3. Stack name `mein-vpc`, **MitNat** wählen → **Next** → **Next** → **Submit**.
4. Auf `CREATE_COMPLETE` warten. Die IDs stehen im Reiter **Outputs**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Anderer Adressbereich | **VpcCidr**, z. B. `10.20.0.0/16` |
| Private Subnetze brauchen Internet | **MitNat** `ja` |
| Grössere Subnetze (/22 statt /24) | überall in `!Cidr` die `8` durch `10` ersetzen |
| NAT später einschalten | Stack → **Update** → **Use existing template** → **MitNat** `ja` |
| IDs an andere Stacks geben | [Export](exports-und-imports-zwischen-stacks.md) |

## Prüfen
VPC → **Subnets**: 4 Subnetze `10.0.0.0/24` bis `10.0.3.0/24` in 2 Zonen.

## Typische Fehler
- Stack lässt sich nicht löschen → im Netz läuft noch etwas (Instanz, Load Balancer). Zuerst löschen.
- `VpcLimitExceeded` → alte VPCs löschen.
- Private Instanz ohne Internet → **MitNat** steht auf `nein`.

## Aufräumen
Zuerst alles im Netz löschen, dann den Stack.

## Mehr dazu
[CloudFormation einfach erklärt](einfach-erklaert.md) · [VPC von Hand](../vpc/eigene-vpc-mit-subnetzen-anlegen.md) · [AWS: VPC](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-vpc.html)
