[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Nested Stacks: grosse Vorlage aufteilen

**Dienst:** CloudFormation, S3 · **Stichwörter:** nested stack, AWS::CloudFormation::Stack, TemplateURL, package, root stack, CAPABILITY_AUTO_EXPAND, verschachtelt, modul

## Ziel
Ein Haupt-Stack `shop` startet zwei Unter-Stacks: Netz und Security Group. Der zweite bekommt die VPC-ID vom ersten.

## Voraussetzungen
Keine.

## Schritte in der Konsole
1. `netz.yaml` und `sg.yaml` (unten) in einen S3-Bucket laden.
2. **Object URL** beider Dateien kopieren.
3. In `haupt.yaml` bei `TemplateURL` die zwei URLs eintragen.
4. CloudFormation → **Create stack** → **With new resources (standard)** → **Upload a template file** → `haupt.yaml` → **Next**.
5. Stack name `shop` → **Next** → Häkchen bei **Capabilities** setzen, falls verlangt → **Next** → **Submit**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
BUCKET=firma-vorlagen-$KONTO
aws s3api create-bucket --bucket $BUCKET \
  --create-bucket-configuration LocationConstraint=$AWS_REGION

# 1. Unter-Vorlage Netz
cat > netz.yaml <<'EOF'
AWSTemplateFormatVersion: "2010-09-09"
Parameters:
  Cidr:
    Type: String
Resources:
  Vpc:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: !Ref Cidr
Outputs:
  VpcId:
    Value: !Ref Vpc
EOF

# 2. Unter-Vorlage Security Group
cat > sg.yaml <<'EOF'
AWSTemplateFormatVersion: "2010-09-09"
Parameters:
  VpcId:
    Type: AWS::EC2::VPC::Id
Resources:
  WebSg:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: HTTPS von ueberall
      VpcId: !Ref VpcId
      SecurityGroupIngress:
        - {IpProtocol: tcp, FromPort: 443, ToPort: 443, CidrIp: 0.0.0.0/0}
Outputs:
  SgId:
    Value: !Ref WebSg
EOF

# 3. Haupt-Vorlage
cat > haupt.yaml <<'EOF'
AWSTemplateFormatVersion: "2010-09-09"
Resources:
  Netz:
    Type: AWS::CloudFormation::Stack
    Properties:
      TemplateURL: netz.yaml
      Parameters:
        Cidr: 10.0.0.0/16
  Sicherheit:
    Type: AWS::CloudFormation::Stack
    Properties:
      TemplateURL: sg.yaml
      Parameters:
        VpcId: !GetAtt Netz.Outputs.VpcId
Outputs:
  WebSg:
    Value: !GetAtt Sicherheit.Outputs.SgId
EOF

# 4. package lädt die Dateien hoch und trägt die URLs ein. Dann ausrollen.
aws cloudformation package --template-file haupt.yaml \
  --s3-bucket $BUCKET --output-template-file haupt-fertig.yaml
aws cloudformation deploy --stack-name shop --template-file haupt-fertig.yaml
```
Legen die Unter-Stacks IAM-Rollen an: `--capabilities CAPABILITY_IAM` ergänzen.

## Prüfen, ob es geht
```bash
aws cloudformation list-stack-resources --stack-name shop \
  --query 'StackResourceSummaries[].[LogicalResourceId,ResourceStatus]' --output table
aws cloudformation describe-stacks --stack-name shop \
  --query 'Stacks[0].Outputs[].[OutputKey,OutputValue]' --output table
```
Erwartet: `Netz` und `Sicherheit` auf `CREATE_COMPLETE`, dazu `sg-…`. In der Konsole tragen die Unter-Stacks das Zeichen **NESTED**.

## Typische Fehler
- `TemplateURL must be a supported URL` → `package` vergessen oder `haupt.yaml` statt `haupt-fertig.yaml` ausgerollt.
- `Embedded stack … was not successfully created` → Grund steht in den Events des **Unter-Stacks**.
- `Template error … Outputs.X` → der Output fehlt in der Unter-Vorlage.
- Unter-Stack ändern oder löschen → nie direkt, immer über den Haupt-Stack.

## Aufräumen
```bash
aws cloudformation delete-stack --stack-name shop
aws cloudformation wait stack-delete-complete --stack-name shop
aws s3 rm s3://$BUCKET --recursive
aws s3api delete-bucket --bucket $BUCKET
```

## Mehr dazu
- AWS: [Nested Stacks](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-nested-stacks.html), [AWS::CloudFormation::Stack](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-cloudformation-stack.html)
- [Exports und Imports](exports-und-imports-zwischen-stacks.md) (wenn Stacks unabhängig bleiben sollen)
