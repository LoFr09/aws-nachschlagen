[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Werte zwischen Stacks weitergeben (Export und ImportValue)

**Dienst:** CloudFormation · **Stichwörter:** export, Fn::ImportValue, outputs, cross stack reference, list-exports, list-imports, cannot be deleted as it is in use, netzwerk stack

## Ziel
Stack `netz` baut ein Netz und gibt dessen ID weiter (Export). Stack `app` benutzt sie (Import).

## Voraussetzungen
Beide Stacks im selben Konto und in derselben Region.

## Schritte in der Konsole
1. Als `netz.yaml` speichern:
   ```yaml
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
   ```
2. Als `app.yaml` speichern:
   ```yaml
   AWSTemplateFormatVersion: "2010-09-09"
   Resources:
     WebSg:
       Type: AWS::EC2::SecurityGroup
       Properties:
         GroupDescription: HTTP von ueberall
         VpcId: !ImportValue netz-VpcId
         SecurityGroupIngress:
           - {IpProtocol: tcp, FromPort: 80, ToPort: 80, CidrIp: 0.0.0.0/0}
   ```
3. CloudFormation → **Create stack** → **With new resources (standard)** → **Upload a template file** → `netz.yaml` → **Next**.
4. Stack name `netz` → **Next** → **Next** → **Submit**. Auf `CREATE_COMPLETE` warten.
5. Dasselbe mit `app.yaml` und Stack name `app`.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Subnetz oder Security Group weitergeben | weiteren Output mit `Export` anlegen |
| Name des Netz-Stacks wählbar | `Fn::ImportValue: !Sub "${NetzStack}-VpcId"` mit Parameter `NetzStack` |
| Wert ändert sich oft | [Parameter Store](../ssm/parameter-in-cloudformation-und-ecs.md) |
| Alles gehört zusammen | [Nested Stacks](nested-stacks.md) |

## Prüfen
Links **Exports** → `netz-VpcId` anklicken. Dort steht `app` als Benutzer.

## Typische Fehler
- `No export named … found` → Name falsch, andere Region oder `netz` noch nicht fertig.
- `cannot be deleted as it is in use` → zuerst `app` löschen.
- `is already exported` → der Name muss einmalig sein. Darum steht der Stack-Name darin.

## Aufräumen
Zuerst `app` löschen, dann `netz`.

## Mehr dazu
[CloudFormation einfach erklärt](einfach-erklaert.md) · [VPC als Vorlage](vpc-als-vorlage.md) · [AWS: Exports](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-stack-exports.html)
