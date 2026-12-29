[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Stack wartet, bis der Webserver wirklich läuft (cfn-init, CreationPolicy)

**Dienst:** CloudFormation, EC2 · **Stichwörter:** cfn-init, cfn-signal, CreationPolicy, ResourceSignal, user data, AWS::CloudFormation::Init, Failed to receive 1 resource signal(s), timeout, webserver

## Ziel
Normal ist ein Stack fertig, sobald die Instanz startet. Hier wartet er, bis der Webserver wirklich läuft. `cfn-init` richtet ein, `cfn-signal` meldet «fertig».

## Voraussetzungen
Default VPC (Standard-Netz) mit Internet. Die Instanz kostet laufend.

## Schritte in der Konsole
1. Als `web.yaml` speichern:
   ```yaml
   AWSTemplateFormatVersion: "2010-09-09"
   Parameters:
     AmiId:
       Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
       Default: /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64
   Resources:
     WebSg:
       Type: AWS::EC2::SecurityGroup
       Properties:
         GroupDescription: HTTP von ueberall
         SecurityGroupIngress:
           - {IpProtocol: tcp, FromPort: 80, ToPort: 80, CidrIp: 0.0.0.0/0}

     Server:
       Type: AWS::EC2::Instance
       CreationPolicy:
         ResourceSignal:
           Count: 1
           Timeout: PT10M
       Metadata:
         AWS::CloudFormation::Init:
           config:
             packages:
               yum:
                 httpd: []
             files:
               /var/www/html/index.html:
                 content: |
                   <h1>Hallo aus cfn-init</h1>
                 mode: "000644"
                 owner: root
                 group: root
             services:
               systemd:
                 httpd:
                   enabled: true
                   ensureRunning: true
       Properties:
         ImageId: !Ref AmiId
         InstanceType: t3.micro
         SecurityGroupIds: [!GetAtt WebSg.GroupId]
         MetadataOptions: {HttpTokens: required}
         Tags: [{Key: Name, Value: !Ref AWS::StackName}]
         UserData:
           Fn::Base64: !Sub |
             #!/bin/bash
             yum install -y aws-cfn-bootstrap
             /opt/aws/bin/cfn-init -v --stack ${AWS::StackName} --resource Server --region ${AWS::Region}
             /opt/aws/bin/cfn-signal -e $? --stack ${AWS::StackName} --resource Server --region ${AWS::Region}
   Outputs:
     Url:
       Value: !Sub "http://${Server.PublicDnsName}"
   ```
2. CloudFormation → **Create stack** → **With new resources (standard)** → **Upload a template file** → `web.yaml` → **Next**.
3. Stack name `web-init` → **Next** → **Next** → **Submit**.
4. Reiter **Events**: Bei `Server` erscheint `Received SUCCESS signal`.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Höchstens 5 Minuten warten | `Timeout: PT5M` |
| Anderes Paket | `httpd` bei `packages` und `services` ersetzen |
| Andere Datei oder anderer Text | Teil `files` |

## Prüfen
Reiter **Outputs** → Adresse öffnen. Du siehst «Hallo aus cfn-init».

## Typische Fehler
- `Failed to receive 1 resource signal(s)` → kein Internet oder das Skript brach vorher ab.
- `Received 1 FAILURE signal(s)` → auf der Instanz `/var/log/cfn-init.log` lesen. Damit sie stehen bleibt, beim Erstellen **Preserve successfully provisioned resources** wählen.
- Meldet immer Erfolg → zwischen `cfn-init` und `cfn-signal` darf nichts stehen.
- `--resource` falsch → dort gehört der Name aus der Vorlage hin (`Server`).

## Aufräumen
Stack löschen, alles darin geht mit.

## Mehr dazu
[CloudFormation einfach erklärt](einfach-erklaert.md) · [Fehlersuche](fehlersuche-rollback.md) · AWS: [cfn-init](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/deploying.applications.html), [CreationPolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-creationpolicy.html)
