[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Vorlage mit Parameters, Conditions und Outputs schreiben

**Dienst:** CloudFormation · **Stichwörter:** cloudformation template, parameters, parameter, outputs, export, importvalue, ref, getatt, sub, conditions, if, novalue, allowedvalues, aws::ec2::vpc::id, pseudo parameter, stackname

## Ziel
Parameters sind Fragen beim Erstellen, z. B. Name und Umgebung. Outputs zeigen am Schluss die Ergebnisse. So passt eine Vorlage für vieles.

## Voraussetzungen
Eine [VPC](../vpc/eigene-vpc-mit-subnetzen-anlegen.md) (eigenes Netz).

## Schritte in der Konsole
1. Als `vorlage.yaml` speichern:
   ```yaml
   AWSTemplateFormatVersion: "2010-09-09"
   Parameters:
     BucketName:
       Type: String
       Default: firma-reports
     Umgebung:
       Type: String
       Default: test
       AllowedValues: [test, prod]
     VpcId:
       Type: AWS::EC2::VPC::Id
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
     WebSg:
       Type: AWS::EC2::SecurityGroup
       Properties:
         GroupDescription: HTTPS aus dem Admin-Netz
         VpcId: !Ref VpcId
         SecurityGroupIngress:
           - {IpProtocol: tcp, FromPort: 443, ToPort: 443, CidrIp: 203.0.113.0/24}
   Outputs:
     BucketArn:
       Value: !GetAtt ReportBucket.Arn
     SecurityGroupId:
       Value: !Ref WebSg
       Export:
         Name: !Sub "${AWS::StackName}-SecurityGroupId"
   ```
2. CloudFormation → **Create stack** → **With new resources (standard)** → **Upload a template file** → Datei → **Next**.
3. Stack name eingeben. Unter **Parameters** Umgebung und VPC wählen → **Next** → **Next** → **Submit**.

## Andere Werte in der Aufgabe?
| Ich will | Schreiben |
|---|---|
| Wert eines Parameters, Name oder ID | `!Ref Name` |
| ARN oder andere Angabe | `!GetAtt Name.Arn` |
| Werte in einen Text setzen | `!Sub "${A}-${B}"` |
| Region oder Kontonummer | `!Ref AWS::Region`, `!Ref AWS::AccountId` |
| Nur in `prod` | `Conditions` und `!If` |
| Wert für andere Stacks | `Export`, dort [ImportValue](exports-und-imports-zwischen-stacks.md) |

## Prüfen
Reiter **Outputs** zeigt `BucketArn` und `SecurityGroupId`.

## Typische Fehler
- Wert abgelehnt → er steht nicht in `AllowedValues`.
- `!GetAtt` abgelehnt → falscher Name nach dem Punkt.
- YAML-Fehler bei `!Sub` → Text in Anführungszeichen setzen.

## Aufräumen
[Stack löschen](stack-loeschen.md). Stacks, die den Export benutzen, zuerst.

## Mehr dazu
[CloudFormation einfach erklärt](einfach-erklaert.md) · [ARN-Aufbau](../../Policy/grundlagen/arn-aufbau.md) · [AWS: Parameters](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/parameters-section-structure.html)
