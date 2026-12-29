[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Eine Vorlage für Test und Produktion (Conditions und Mappings)

**Dienst:** CloudFormation, EC2 · **Stichwörter:** conditions, mappings, Fn::If, Fn::FindInMap, Fn::Equals, AWS::NoValue, umgebung, test, prod, parameter, instanztyp

## Ziel
Eine Vorlage für zwei Umgebungen: `test` bekommt eine kleine Instanz, `prod` eine grössere und einen Alarm.

## Voraussetzungen
Default VPC (Standard-Netz) in der Region. Die Instanz kostet laufend.

## Schritte in der Konsole
1. Als `umgebung.yaml` speichern:
   ```yaml
   AWSTemplateFormatVersion: "2010-09-09"
   Parameters:
     Umgebung:
       Type: String
       Default: test
       AllowedValues: [test, prod]
     AmiId:
       Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
       Default: /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64
   Mappings:
     Groesse:
       test: {Typ: t3.micro}
       prod: {Typ: t3.small}
   Conditions:
     IstProd: !Equals [!Ref Umgebung, prod]
   Resources:
     Server:
       Type: AWS::EC2::Instance
       Properties:
         ImageId: !Ref AmiId
         InstanceType: !FindInMap [Groesse, !Ref Umgebung, Typ]
         Monitoring: !If [IstProd, true, false]
         Tags: [{Key: Name, Value: !Sub "app-${Umgebung}"}]
     CpuAlarm:
       Type: AWS::CloudWatch::Alarm
       Condition: IstProd
       Properties:
         Namespace: AWS/EC2
         MetricName: CPUUtilization
         Dimensions: [{Name: InstanceId, Value: !Ref Server}]
         Statistic: Average
         Period: 300
         EvaluationPeriods: 2
         Threshold: 80
         ComparisonOperator: GreaterThanThreshold
   ```
2. CloudFormation → **Create stack** → **With new resources (standard)** → **Upload a template file** → `umgebung.yaml` → **Next**.
3. Stack name `app-test`, **Umgebung** `test` → **Next** → **Next** → **Submit**.
4. Wiederholen mit `app-prod` und `prod`.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Nimm |
|---|---|
| Ressource nur in `prod` | `Condition: IstProd` unter `Type` |
| Wert nur in `prod` anders | `!If [IstProd, a, b]` |
| Eigenschaft in `test` weglassen | `!If [IstProd, a, !Ref AWS::NoValue]` |
| Grösse, Zahl oder AMI aus einer Liste | `Mappings` und `!FindInMap` |

## Prüfen
Reiter **Resources**: `app-test` hat nur `Server`, `app-prod` auch `CpuAlarm`.

## Typische Fehler
- `Unresolved resource dependencies` → `!Ref` auf etwas, das in dieser Umgebung fehlt. Dort auch `Condition` setzen.
- `!FindInMap` findet nichts → Name in der Liste muss genau dem Parameterwert entsprechen.
- `!Ref` in `Mappings` → nicht erlaubt, nur feste Werte.

## Aufräumen
Beide Stacks löschen.

## Mehr dazu
[CloudFormation einfach erklärt](einfach-erklaert.md) · AWS: [Conditions](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/conditions-section-structure.html), [Mappings](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/mappings-section-structure.html)
