[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Nested Stacks: grosse Vorlage aufteilen

**Dienst:** CloudFormation, S3 · **Stichwörter:** nested stack, AWS::CloudFormation::Stack, TemplateURL, package, root stack, CAPABILITY_AUTO_EXPAND, verschachtelt, modul

## Ziel
Ein Haupt-Stack startet Unter-Stacks. So teilst du eine grosse Vorlage auf. Hier: Netz und Security Group (Firewall).

## Schritte in der Konsole
1. Als `netz.yaml` speichern:
   ```yaml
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
   ```
2. Als `sg.yaml` speichern:
   ```yaml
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
   ```
3. S3 → **Create bucket** → Name `firma-vorlagen-111122223333` → beide Dateien hochladen.
4. Als `haupt.yaml` speichern. Bei `TemplateURL` die **Object URL** der Dateien aus S3 eintragen:
   ```yaml
   AWSTemplateFormatVersion: "2010-09-09"
   Resources:
     Netz:
       Type: AWS::CloudFormation::Stack
       Properties:
         TemplateURL: https://firma-vorlagen-111122223333.s3.eu-central-1.amazonaws.com/netz.yaml
         Parameters:
           Cidr: 10.0.0.0/16
     Sicherheit:
       Type: AWS::CloudFormation::Stack
       Properties:
         TemplateURL: https://firma-vorlagen-111122223333.s3.eu-central-1.amazonaws.com/sg.yaml
         Parameters:
           VpcId: !GetAtt Netz.Outputs.VpcId
   ```
5. CloudFormation → **Create stack** → **With new resources (standard)** → **Upload a template file** → `haupt.yaml` → **Next**.
6. Stack name `shop` → **Next** → Häkchen bei **Capabilities** setzen, falls verlangt → **Next** → **Submit**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Noch ein Teil | weiteren Block mit `AWS::CloudFormation::Stack` |
| Wert vom einen zum anderen | `!GetAtt Netz.Outputs.NAME` |
| Stacks sollen unabhängig sein | [Export und Import](exports-und-imports-zwischen-stacks.md) |

## Prüfen
In der Liste stehen drei Stacks auf `CREATE_COMPLETE`. Zwei tragen das Zeichen **NESTED**.

## Typische Fehler
- `TemplateURL must be a supported URL` → Dateiname statt ganzer Adresse eingetragen.
- `Embedded stack … was not successfully created` → Grund steht in den **Events** des Unter-Stacks.
- `Template error … Outputs` → der Output fehlt in der Unter-Vorlage.
- Unter-Stack ändern oder löschen → nur über den Haupt-Stack.

## Aufräumen
Stack `shop` löschen, dann den Bucket leeren und löschen.

## Mehr dazu
[CloudFormation einfach erklärt](einfach-erklaert.md) · [AWS: Nested Stacks](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-nested-stacks.html)
