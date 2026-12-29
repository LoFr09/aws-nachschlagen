[Startseite](../../../README.md) · [CloudFormation](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Webserver mit einer Vorlage aufbauen (CloudFormation)

**Dienst:** CloudFormation · **Stichwörter:** template, vorlage, yaml, stack, ec2, security group, user data, fn::base64, sub, parameter, outputs, ami ssm parameter

## Aufgabe

Ein Webserver soll sich mit einer einzigen Vorlage aufbauen und wieder löschen lassen. VPC, Subnetz und Text sind wählbar, die Adresse steht am Schluss in den Ausgaben.

## Lösung

<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

1. Als `webserver.yaml` speichern:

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

2. **CloudFormation > Stack erstellen > Vorlagendatei hochladen**, Datei wählen.
3. Name `webserver`, VPC, öffentliches Subnetz und Text wählen.
4. Weiter bis zum Schluss und absenden.

`AmiId` holt immer das aktuelle Amazon Linux. So stimmt die Vorlage in jeder Region.

</details>

## Prüfen

Warten auf `CREATE_COMPLETE`. Im Reiter **Ausgaben** die Adresse öffnen. Der Webserver braucht nach `CREATE_COMPLETE` noch etwas Zeit.

## Wenn es nicht geht

- `ROLLBACK_COMPLETE` → im Tab **Ereignisse** die **erste** rote Zeile lesen. Den Stack löschen und neu erstellen.
- Fehler beim Einlesen → Einrückung. Nur Leerzeichen, keine Tabs.
- Seite lädt nicht → Subnetz ohne Weg ins Internet gewählt.
- Eigene Variable im Skript → `${!NAME}` schreiben, sonst sucht CloudFormation einen Parameter.

## Aufräumen

Stack löschen, alles darin geht mit. Die Instanz kostet, solange sie läuft.
