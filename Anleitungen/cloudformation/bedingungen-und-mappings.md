[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Eine Vorlage für Test und Produktion (Conditions und Mappings)

**Dienst:** CloudFormation, EC2 · **Stichwörter:** conditions, mappings, Fn::If, Fn::FindInMap, Fn::Equals, AWS::NoValue, umgebung, test, prod, parameter, instanztyp

## Ziel
Dieselbe Vorlage baut in `test` eine kleine Instanz und in `prod` eine grössere mit zusätzlichem Volume und Alarm.

## Voraussetzungen
Default VPC in der Region. Die Instanz kostet, solange sie läuft.

| Werkzeug | Wofür |
|---|---|
| `Mappings` + `!FindInMap` | Wert aus einer Tabelle holen |
| `Condition:` an der Ressource | Ressource nur manchmal anlegen |
| `!If` | Wert nur manchmal setzen |

## Schritte in der Konsole
1. Vorlage unten als `umgebung.yaml` speichern.
2. CloudFormation → **Create stack** → **With new resources (standard)** → **Upload a template file** → `umgebung.yaml` → **Next**.
3. Stack name `app-test`, **Umgebung** `test` → **Next** → **Next** → **Submit**.
4. Für Produktion wiederholen mit `app-prod` und `prod`.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
cat > umgebung.yaml <<'EOF'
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
    test:
      Typ: t3.micro
    prod:
      Typ: t3.small

Conditions:
  IstProd: !Equals [!Ref Umgebung, prod]

Resources:
  Server:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !Ref AmiId
      InstanceType: !FindInMap [Groesse, !Ref Umgebung, Typ]
      Monitoring: !If [IstProd, true, false]
      BlockDeviceMappings: !If
        - IstProd
        - - DeviceName: /dev/xvda
            Ebs: {VolumeSize: 20, VolumeType: gp3, Encrypted: true}
        - !Ref AWS::NoValue
      Tags:
        - {Key: Name, Value: !Sub "app-${Umgebung}"}

  DatenVolume:
    Type: AWS::EC2::Volume
    Condition: IstProd
    Properties:
      AvailabilityZone: !GetAtt Server.AvailabilityZone
      Size: 10
      VolumeType: gp3
      Encrypted: true
  DatenVolumeAnbindung:
    Type: AWS::EC2::VolumeAttachment
    Condition: IstProd
    Properties:
      Device: /dev/sdf
      InstanceId: !Ref Server
      VolumeId: !Ref DatenVolume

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

Outputs:
  ServerId:
    Value: !Ref Server
  VolumeId:
    Condition: IstProd
    Value: !Ref DatenVolume
EOF

aws cloudformation deploy --stack-name app-test \
  --template-file umgebung.yaml --parameter-overrides Umgebung=test
aws cloudformation deploy --stack-name app-prod \
  --template-file umgebung.yaml --parameter-overrides Umgebung=prod
```

## Prüfen, ob es geht
```bash
for S in app-test app-prod; do
  echo "== $S"
  aws cloudformation describe-stack-resources --stack-name $S \
    --query 'StackResources[].[LogicalResourceId,ResourceType]' --output table
done
```
Erwartet: `app-test` hat nur `Server`. `app-prod` hat zusätzlich Volume, Anbindung und Alarm.

## Typische Fehler
- `Unresolved resource dependencies` → `!Ref` auf eine Ressource, die wegen der Condition fehlt. Auch dort `Condition:` oder `!If` setzen.
- `!FindInMap` findet nichts → Schlüssel der Map muss genau dem Parameterwert entsprechen.
- `!Ref` in `Mappings` → geht nicht, dort stehen nur feste Werte.
- `!If` in `Resources` um eine ganze Ressource → geht nicht, dafür `Condition:` nehmen.
- Conditions auf Werte von Ressourcen → geht nicht, nur auf Parameter und Mappings.

## Aufräumen
```bash
aws cloudformation delete-stack --stack-name app-test
aws cloudformation delete-stack --stack-name app-prod
aws cloudformation wait stack-delete-complete --stack-name app-test
aws cloudformation wait stack-delete-complete --stack-name app-prod
```

## Mehr dazu
- AWS: [Conditions](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/conditions-section-structure.html), [Mappings](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/mappings-section-structure.html), [Fn::If und weitere](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/intrinsic-function-reference-conditions.html)
- [Parameter und Outputs](vorlage-mit-parametern-und-outputs.md)
