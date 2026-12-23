[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Vorlage mit Parameters, Conditions und Outputs schreiben

**Dienst:** CloudFormation · **Stichwörter:** cloudformation template, parameters, parameter, outputs, export, importvalue, ref, getatt, sub, conditions, if, novalue, allowedvalues, aws::ec2::vpc::id, pseudo parameter, stackname

## Ziel

Eine Vorlage, die sich mit Parametern anpassen lässt (Name, Umgebung, VPC) und ihre wichtigen Werte als Outputs ausgibt, damit andere Stacks oder du sie weiterverwenden können.

## Voraussetzungen

Grundablauf Stack erstellen: [stack-aus-vorlage-erstellen.md](stack-aus-vorlage-erstellen.md). Für den Parameter `VpcId` eine bestehende VPC in der Region (siehe [../vpc/eigene-vpc-mit-subnetzen-anlegen.md](../vpc/eigene-vpc-mit-subnetzen-anlegen.md)).

Vorlage `bucket-mit-parametern.yaml`:

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: Report-Bucket und Security Group, anpassbar ueber Parameter

Parameters:
  BucketName:
    Type: String
    Default: firma-reports
    AllowedPattern: "[a-z0-9-]+"
    Description: Grundname des Buckets, nur Kleinbuchstaben, Zahlen, Bindestriche
  Umgebung:
    Type: String
    Default: test
    AllowedValues:
      - test
      - prod
    Description: test oder prod
  VpcId:
    Type: AWS::EC2::VPC::Id
    Description: VPC fuer die Security Group
  AdminCidr:
    Type: String
    Default: 203.0.113.0/24
    Description: Netz, das per HTTPS zugreifen darf

Conditions:
  IstProd: !Equals [!Ref Umgebung, prod]

Resources:
  ReportBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "${BucketName}-${Umgebung}"
      VersioningConfiguration: !If
        - IstProd
        - Status: Enabled
        - !Ref AWS::NoValue
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true
      Tags:
        - Key: Umgebung
          Value: !Ref Umgebung

  ReportBucketPolicy:
    Type: AWS::S3::BucketPolicy
    Properties:
      Bucket: !Ref ReportBucket
      PolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Sid: NurHttps
            Effect: Deny
            Principal: "*"
            Action: "s3:*"
            Resource:
              - !GetAtt ReportBucket.Arn
              - !Sub "${ReportBucket.Arn}/*"
            Condition:
              Bool:
                aws:SecureTransport: "false"

  WebSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: HTTPS aus dem Admin-Netz
      VpcId: !Ref VpcId
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 443
          ToPort: 443
          CidrIp: !Ref AdminCidr
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-web-sg"

Outputs:
  BucketName:
    Description: Name des Buckets
    Value: !Ref ReportBucket
    Export:
      Name: !Sub "${AWS::StackName}-BucketName"
  BucketArn:
    Description: ARN des Buckets
    Value: !GetAtt ReportBucket.Arn
  SecurityGroupId:
    Description: ID der Security Group
    Value: !GetAtt WebSecurityGroup.GroupId
    Export:
      Name: !Sub "${AWS::StackName}-SecurityGroupId"
```

Was die Bausteine tun:

- `!Ref Parameter` setzt den Parameterwert ein. `!Ref Ressource` gibt die Haupt-ID zurück (beim Bucket den Namen, bei der Security Group die ID).
- `!GetAtt Ressource.Attribut` holt ein bestimmtes Attribut, z. B. `Arn` oder `GroupId`.
- `!Sub "${A}-${B}"` setzt Werte in einen Text ein. `${ReportBucket.Arn}` geht dort auch.
- `AWS::StackName`, `AWS::Region`, `AWS::AccountId` sind Pseudo-Parameter, die es immer gibt.
- `Conditions` + `!If`: Versioning nur in `prod`. `!Ref AWS::NoValue` heisst: Eigenschaft weglassen.
- `Type: AWS::EC2::VPC::Id` prüft beim Erstellen, ob es die VPC gibt. In der Konsole erscheint eine Auswahlliste.
- `Export` macht einen Output für andere Stacks im selben Konto und in derselben Region nutzbar.

Anderer Stack liest den Export so:

```yaml
      VpcSecurityGroupIds:
        - !ImportValue firma-reports-stack-SecurityGroupId
```

## Schritte in der Konsole

Wie in [stack-aus-vorlage-erstellen.md](stack-aus-vorlage-erstellen.md). Auf der Seite **Specify stack details** stehen im Abschnitt **Parameters** die vier Felder mit den Standardwerten. `VpcId` aus der Liste wählen, `Umgebung` aus `test`/`prod` wählen. Nach dem Erstellen zeigt der Reiter **Outputs** die drei Ausgaben und die Exportnamen.

## Schritte mit der CLI

```bash
VPC_ID=$(aws ec2 describe-vpcs --filters Name=cidr,Values=10.0.0.0/16 \
  --query 'Vpcs[0].VpcId' --output text)

aws cloudformation create-stack \
  --stack-name firma-reports-stack \
  --template-body file://bucket-mit-parametern.yaml \
  --parameters \
    ParameterKey=Umgebung,ParameterValue=prod \
    ParameterKey=VpcId,ParameterValue="$VPC_ID"
# BucketName und AdminCidr nicht angegeben → Default aus der Vorlage

aws cloudformation wait stack-create-complete --stack-name firma-reports-stack

# Gleiches mit deploy (anlegen oder aktualisieren)
# aws cloudformation deploy --template-file bucket-mit-parametern.yaml \
#   --stack-name firma-reports-stack --parameter-overrides Umgebung=prod VpcId="$VPC_ID"
```

## Prüfen, ob es geht

```bash
aws cloudformation describe-stacks --stack-name firma-reports-stack \
  --query 'Stacks[0].Parameters[].[ParameterKey,ParameterValue]' --output table

aws cloudformation describe-stacks --stack-name firma-reports-stack \
  --query 'Stacks[0].Outputs[].[OutputKey,OutputValue,ExportName]' --output table
# erwartet: BucketName = firma-reports-prod, BucketArn, SecurityGroupId = sg-...

aws cloudformation list-exports --query "Exports[?starts_with(Name, 'firma-reports-stack')].[Name,Value]"
```

## Typische Fehler

- Parameterwert wird abgelehnt → passt nicht zu `AllowedValues` oder `AllowedPattern` → Wert aus der erlaubten Liste nehmen.
- `!GetAtt` mit falschem Attributnamen → Vorlage wird abgelehnt → Attributnamen in der Referenz des Ressourcentyps nachschlagen (z. B. `GroupId` bei der Security Group).
- `!Sub` ohne Anführungszeichen und mit `:` im Text → YAML-Fehler → Text immer in `"..."`.
- Kurzform verschachtelt: `!Sub` in `!Ref` oder `!If` in `!If` mit falscher Einrückung → bei Unsicherheit Langform benutzen: `Fn::Sub:`, `Ref:`, `Fn::GetAtt: [ReportBucket, Arn]`.
- Stack lässt sich nicht löschen, weil ein Export noch von einem anderen Stack importiert wird → zuerst den importierenden Stack löschen oder anpassen.
- Security Group landet in der falschen VPC → `VpcId` in der Vorlage vergessen oder beim Erstellen die falsche VPC gewählt → `VpcId: !Ref VpcId` setzen und richtige VPC wählen.

## Aufräumen

[stack-loeschen.md](stack-loeschen.md). Stacks, die Exporte importieren, zuerst löschen.

## Passende Policys

- [../../Policy/s3/s3-bucket-policy-nur-https.md](../../Policy/s3/s3-bucket-policy-nur-https.md)
- [../../Policy/ec2/ec2-security-groups-in-einer-vpc.md](../../Policy/ec2/ec2-security-groups-in-einer-vpc.md)
- [../../Policy/grundlagen/arn-aufbau.md](../../Policy/grundlagen/arn-aufbau.md)
