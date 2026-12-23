[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# VPC mit öffentlichen und privaten Subnetzen als Vorlage

**Dienst:** CloudFormation, VPC · **Stichwörter:** vpc vorlage, template, subnetz, internet gateway, nat gateway, route table, zwei az, Fn::GetAZs, Fn::Cidr, yaml

## Ziel
Eine Vorlage baut ein VPC mit 2 öffentlichen und 2 privaten Subnetzen in 2 AZs. Das NAT Gateway (Internet für private Subnetze) lässt sich ein- und ausschalten.

## Voraussetzungen
NAT Gateway und Elastic IP kosten laufend. Voreinstellung ist darum `nein`.

## Schritte in der Konsole
1. Vorlage unten als `vpc.yaml` speichern.
2. CloudFormation → **Create stack** → **With new resources (standard)**.
3. **Upload a template file** → `vpc.yaml` → **Next**.
4. Stack name `mein-vpc`, **MitNat** wählen → **Next** → **Next** → **Submit**.
5. Warten auf `CREATE_COMPLETE`. IDs stehen im Reiter **Outputs**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
cat > vpc.yaml <<'EOF'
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
EOF

aws cloudformation deploy --stack-name mein-vpc --template-file vpc.yaml \
  --parameter-overrides MitNat=nein
```
NAT später einschalten: denselben Befehl mit `MitNat=ja` ausführen.

## Prüfen, ob es geht
```bash
aws cloudformation describe-stacks --stack-name mein-vpc \
  --query 'Stacks[0].Outputs[].[OutputKey,OutputValue]' --output table
VPC_ID=$(aws cloudformation describe-stacks --stack-name mein-vpc \
  --query "Stacks[0].Outputs[?OutputKey=='VpcId'].OutputValue" --output text)
aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID \
  --query 'Subnets[].[CidrBlock,AvailabilityZone,MapPublicIpOnLaunch]' --output table
```
Erwartet: 4 Subnetze `10.0.0.0/24` bis `10.0.3.0/24` in 2 AZs, zwei davon mit `True`.

## Typische Fehler
- Zu wenige IPs → die `8` bei `!Cidr` steht für /24. `10` ergibt /22.
- Stack lässt sich nicht löschen → im VPC läuft noch etwas (Instanz, ALB, Endpoint). Zuerst löschen.
- `VpcLimitExceeded` → alte VPCs löschen.
- Private Instanz hat kein Internet → `MitNat=ja` setzen.

## Aufräumen
```bash
aws cloudformation delete-stack --stack-name mein-vpc
aws cloudformation wait stack-delete-complete --stack-name mein-vpc
```

## Mehr dazu
- AWS: [AWS::EC2::VPC](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-vpc.html)
- [IDs an andere Stacks weitergeben](exports-und-imports-zwischen-stacks.md)
- [VPC von Hand](../vpc/eigene-vpc-mit-subnetzen-anlegen.md)
