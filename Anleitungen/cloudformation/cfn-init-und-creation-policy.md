[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Stack wartet, bis der Webserver wirklich läuft (cfn-init, CreationPolicy)

**Dienst:** CloudFormation, EC2 · **Stichwörter:** cfn-init, cfn-signal, CreationPolicy, ResourceSignal, user data, AWS::CloudFormation::Init, Failed to receive 1 resource signal(s), timeout, webserver

## Ziel
Der Stack wird erst `CREATE_COMPLETE`, wenn Apache installiert ist und läuft. Klappt das nicht, schlägt der Stack fehl.

## Voraussetzungen
Default VPC mit öffentlichen Subnetzen. Die Instanz braucht Internet für Pakete und Signal. Sie kostet, solange sie läuft.

## Schritte in der Konsole
1. Vorlage unten als `web.yaml` speichern.
2. CloudFormation → **Create stack** → **With new resources (standard)** → **Upload a template file** → `web.yaml` → **Next**.
3. Stack name `web-init` → **Next** → **Next** → **Submit**.
4. Reiter **Events**: bei `Server` erscheint `Received SUCCESS signal`.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
cat > web.yaml <<'EOF'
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
EOF
aws cloudformation deploy --stack-name web-init --template-file web.yaml
```
Zum Suchen von Fehlern `--disable-rollback` anhängen, dann bleibt die Instanz stehen.

## Prüfen, ob es geht
```bash
URL=$(aws cloudformation describe-stacks --stack-name web-init \
  --query "Stacks[0].Outputs[?OutputKey=='Url'].OutputValue" --output text)
curl $URL
```
Erwartet: `<h1>Hallo aus cfn-init</h1>` direkt nach `CREATE_COMPLETE`.

## Typische Fehler
- `Failed to receive 1 resource signal(s) within the specified duration` → Instanz hat kein Internet, oder das Skript brach vor `cfn-signal` ab.
- `Received 1 FAILURE signal(s)` → `cfn-init` hatte einen Fehler. Auf der Instanz `/var/log/cfn-init.log` und `/var/log/cloud-init-output.log` lesen.
- Signal immer erfolgreich → zwischen `cfn-init` und `cfn-signal -e $?` darf kein anderer Befehl stehen.
- Falscher Name bei `--resource` → der logische Name aus der Vorlage gehört hin (`Server`).
- Änderung an `Metadata` wirkt nicht → `cfn-init` läuft nur beim ersten Start.

## Aufräumen
```bash
aws cloudformation delete-stack --stack-name web-init
aws cloudformation wait stack-delete-complete --stack-name web-init
```

## Mehr dazu
- AWS: [Anwendungen mit cfn-init](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/deploying.applications.html), [CreationPolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-creationpolicy.html), [cfn-signal](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/cfn-signal.html)
- [Fehlersuche: Rollback](fehlersuche-rollback.md)
