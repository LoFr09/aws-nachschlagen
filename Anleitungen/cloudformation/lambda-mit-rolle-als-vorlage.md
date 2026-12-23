[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda-Funktion mit eigener Rolle als Vorlage

**Dienst:** CloudFormation, Lambda, IAM · **Stichwörter:** lambda vorlage, AWS::Lambda::Function, AWS::IAM::Role, ZipFile, inline code, CAPABILITY_IAM, InsufficientCapabilitiesException, umgebungsvariable, log group

## Ziel
Eine Vorlage erstellt eine Python-Funktion, ihre Rolle mit Leserecht auf einen Bucket und die Log Group.

## Voraussetzungen
Keine.

## Schritte in der Konsole
1. Vorlage unten als `lambda.yaml` speichern.
2. CloudFormation → **Create stack** → **With new resources (standard)**.
3. **Upload a template file** → `lambda.yaml` → **Next**.
4. Stack name `bucket-lister` → **Next**.
5. Unten **I acknowledge that this template may create IAM resources** ankreuzen → **Next**.
6. **Submit**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
cat > lambda.yaml <<'EOF'
AWSTemplateFormatVersion: "2010-09-09"
Description: Lambda mit eigener Rolle
Resources:
  Daten:
    Type: AWS::S3::Bucket

  LogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: !Sub "/aws/lambda/${AWS::StackName}"
      RetentionInDays: 14

  Rolle:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              Service: lambda.amazonaws.com
            Action: sts:AssumeRole
      Policies:
        - PolicyName: rechte
          PolicyDocument:
            Version: "2012-10-17"
            Statement:
              - Effect: Allow
                Action: [logs:CreateLogStream, logs:PutLogEvents]
                Resource: !GetAtt LogGroup.Arn
              - Effect: Allow
                Action: s3:ListBucket
                Resource: !GetAtt Daten.Arn

  Funktion:
    Type: AWS::Lambda::Function
    DependsOn: LogGroup
    Properties:
      FunctionName: !Ref AWS::StackName
      Runtime: python3.14
      Handler: index.handler
      Role: !GetAtt Rolle.Arn
      Timeout: 10
      Environment:
        Variables:
          BUCKET: !Ref Daten
      Code:
        ZipFile: |
          import os
          import boto3

          s3 = boto3.client("s3")

          def handler(event, context):
              antwort = s3.list_objects_v2(Bucket=os.environ["BUCKET"])
              namen = [o["Key"] for o in antwort.get("Contents", [])]
              print("Dateien:", namen)
              return {"anzahl": len(namen), "dateien": namen}
Outputs:
  FunktionName:
    Value: !Ref Funktion
  BucketName:
    Value: !Ref Daten
EOF
aws cloudformation deploy --stack-name bucket-lister \
  --template-file lambda.yaml --capabilities CAPABILITY_IAM
```
Code mit eigenen Paketen: als Zip in S3 legen und `Code: {S3Bucket: …, S3Key: …}` schreiben.

## Prüfen, ob es geht
```bash
BUCKET=$(aws cloudformation describe-stacks --stack-name bucket-lister \
  --query "Stacks[0].Outputs[?OutputKey=='BucketName'].OutputValue" --output text)
echo hallo > test.txt
aws s3 cp test.txt s3://$BUCKET/test.txt
aws lambda invoke --function-name bucket-lister \
  --cli-binary-format raw-in-base64-out --payload '{}' antwort.json
cat antwort.json
```
Erwartet: `{"anzahl": 1, "dateien": ["test.txt"]}`.

## Typische Fehler
- `InsufficientCapabilitiesException` → `--capabilities CAPABILITY_IAM` fehlt. Hat die Rolle einen festen `RoleName`: `CAPABILITY_NAMED_IAM`.
- `Unable to import module` → Code in `ZipFile` heisst immer `index`, der Handler also `index.handler`.
- `AccessDenied` in der Funktion → `Resource` prüfen: `ListBucket` braucht die Bucket-ARN, `GetObject` die ARN mit `/*`.
- Log Group existiert schon → alte Log Group löschen oder anderen Stack-Namen nehmen.
- Neuer Zip-Code wird nicht übernommen → `S3Key` muss sich ändern.

## Aufräumen
```bash
aws s3 rm s3://$BUCKET --recursive
aws cloudformation delete-stack --stack-name bucket-lister
aws cloudformation wait stack-delete-complete --stack-name bucket-lister
```

## Mehr dazu
- AWS: [Lambda Code in der Vorlage](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-properties-lambda-function-code.html), [Runtimes](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html)
- [Funktion von Hand anlegen](../lambda/funktion-mit-eigener-rolle-erstellen.md)
- [Policy: Trust für Lambda](../../Policy/vertrauen/trust-lambda.md)
