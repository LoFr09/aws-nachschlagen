[Startseite](../../../README.md) · [CloudFormation](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Webserver mit einer Vorlage aufbauen (CloudFormation)

**Dienst:** CloudFormation · **Stichwörter:** template, vorlage, yaml, stack, ec2, security group, user data, fn::base64, sub, parameter, outputs, ami ssm parameter

## Aufgabe

Ein Webserver soll sich mit einer einzigen Vorlage aufbauen und wieder löschen lassen. VPC, Subnetz und Text sind wählbar, die Adresse steht am Schluss in den Ausgaben.

## Lösung

Datei `webserver.yaml`:

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: Webserver mit Security Group

Parameters:
  VpcId:
    Type: AWS::EC2::VPC::Id
  SubnetId:
    Type: AWS::EC2::Subnet::Id
  SeitenText:
    Type: String
    Default: MEIN-TEXT
  AmiId:
    Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
    Default: /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64

Resources:
  WebSG:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: HTTP von ueberall
      VpcId: !Ref VpcId
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0

  WebServer:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !Ref AmiId
      InstanceType: t3.micro
      NetworkInterfaces:
        - DeviceIndex: "0"
          SubnetId: !Ref SubnetId
          AssociatePublicIpAddress: true
          GroupSet:
            - !Ref WebSG
      UserData:
        Fn::Base64: !Sub |
          #!/bin/bash
          dnf install -y httpd
          echo "<h1>${SeitenText}</h1>" > /var/www/html/index.html
          systemctl enable --now httpd
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-web"

Outputs:
  Adresse:
    Value: !Sub "http://${WebServer.PublicIp}"
```

*Warum der AMI-Parameter:* AMI-IDs sind in jeder Region anders und ändern sich. AWS hält unter diesem Pfad immer die aktuelle bereit.

**Konsole:** CloudFormation > Stack erstellen > Vorlagendatei hochladen > Parameter wählen.

```bash
aws cloudformation validate-template --template-body file://webserver.yaml
aws cloudformation deploy --stack-name webserver --template-file webserver.yaml \
  --parameter-overrides VpcId=vpc-0123456789abcdef0 SubnetId=subnet-0123456789abcdef0 SeitenText=Hallo
```

## Prüfen

```bash
aws cloudformation describe-stacks --stack-name webserver --query 'Stacks[0].Outputs' --output table
```

Die Adresse im Browser öffnen. `CREATE_COMPLETE` heisst nur, dass die Instanz läuft. Der Webserver braucht noch etwas länger.

## Wenn es nicht geht

- `ROLLBACK_COMPLETE` → im Tab **Ereignisse** die **erste** rote Zeile lesen. Den Stack löschen und neu erstellen.
- Fehler beim Einlesen → Einrückung. Nur Leerzeichen, keine Tabs.
- Shell-Variable im Skript mit `!Sub` → `${!NAME}` schreiben, sonst sucht CloudFormation einen Parameter.

## Aufräumen

Stack löschen, alles darin geht mit.
