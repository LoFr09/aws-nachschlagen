[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Werte zwischen Stacks weitergeben (Export und ImportValue)

**Dienst:** CloudFormation · **Stichwörter:** export, Fn::ImportValue, outputs, cross stack reference, list-exports, list-imports, cannot be deleted as it is in use, netzwerk stack

## Ziel
Stack `netz` gibt seine VPC-ID weiter. Stack `app` verwendet sie.

## Voraussetzungen
Beide Stacks im selben Konto und in derselben Region.

## Schritte in der Konsole
1. CloudFormation → **Create stack** → **With new resources (standard)** → **Upload a template file** → `netz.yaml` (unten) → **Next**.
2. Stack name `netz` → **Next** → **Next** → **Submit**. Auf `CREATE_COMPLETE` warten.
3. Links **Exports**: `netz-VpcId` steht in der Liste.
4. Schritte 1 und 2 mit `app.yaml` und Stack name `app` wiederholen.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1

# 1. Stack, der exportiert
cat > netz.yaml <<'EOF'
AWSTemplateFormatVersion: "2010-09-09"
Resources:
  Vpc:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16
Outputs:
  VpcId:
    Value: !Ref Vpc
    Export:
      Name: !Sub "${AWS::StackName}-VpcId"
EOF
aws cloudformation deploy --stack-name netz --template-file netz.yaml

# 2. Stack, der importiert
cat > app.yaml <<'EOF'
AWSTemplateFormatVersion: "2010-09-09"
Parameters:
  NetzStack:
    Type: String
    Default: netz
Resources:
  WebSg:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: HTTP von ueberall
      VpcId:
        Fn::ImportValue: !Sub "${NetzStack}-VpcId"
      SecurityGroupIngress:
        - {IpProtocol: tcp, FromPort: 80, ToPort: 80, CidrIp: 0.0.0.0/0}
Outputs:
  SgId:
    Value: !Ref WebSg
EOF
aws cloudformation deploy --stack-name app --template-file app.yaml
```

## Prüfen, ob es geht
```bash
aws cloudformation list-exports --query 'Exports[].[Name,Value]' --output table
aws cloudformation list-imports --export-name netz-VpcId --query Imports
```
Erwartet: `netz-VpcId` mit `vpc-…` und als Benutzer der Stack `app`.

## Typische Fehler
- `No export named … found` → Export-Name falsch, andere Region oder `netz` noch nicht fertig.
- `Export … cannot be deleted as it is in use by app` → zuerst `app` löschen oder dort den Import entfernen.
- `Export with name … is already exported` → Name muss pro Konto und Region eindeutig sein. Darum den Stack-Namen einbauen.
- `!ImportValue !Sub …` gibt einen Fehler → aussen die lange Form `Fn::ImportValue:` schreiben wie oben.
- Exportierter Wert lässt sich nicht ändern → er ist in Gebrauch. Für Werte, die sich ändern, besser [Parameter Store](../ssm/parameter-in-cloudformation-und-ecs.md).

## Aufräumen
Umgekehrte Reihenfolge:
```bash
aws cloudformation delete-stack --stack-name app
aws cloudformation wait stack-delete-complete --stack-name app
aws cloudformation delete-stack --stack-name netz
aws cloudformation wait stack-delete-complete --stack-name netz
```

## Mehr dazu
- AWS: [Exports](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-stack-exports.html)
- [Nested Stacks](nested-stacks.md) (wenn alles zusammengehört)
- [Ganzes VPC als Vorlage](vpc-als-vorlage.md)
