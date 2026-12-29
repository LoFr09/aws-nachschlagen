[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda-Funktion mit eigener Rolle als Vorlage

**Dienst:** CloudFormation, Lambda, IAM · **Stichwörter:** lambda vorlage, AWS::Lambda::Function, AWS::IAM::Role, ZipFile, inline code, CAPABILITY_IAM, InsufficientCapabilitiesException, umgebungsvariable, log group

## Ziel
Eine Vorlage baut eine Lambda-Funktion (Code ohne Server), ihre Rolle (Rechte), einen Bucket und die Log Group. Die Funktion listet die Dateien im Bucket auf.

## Schritte in der Konsole
1. Als `lambda.yaml` speichern:
   ```yaml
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
   ```
2. CloudFormation → **Create stack** → **With new resources (standard)** → **Upload a template file** → `lambda.yaml` → **Next**.
3. Stack name `bucket-lister` → **Next**.
4. **I acknowledge that this template may create IAM resources** ankreuzen → **Next** → **Submit**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Dateien lesen | `Action: s3:GetObject`, `Resource: !Sub "${Daten.Arn}/*"` |
| In DynamoDB schreiben | `Action: dynamodb:PutItem`, `Resource` = ARN der Tabelle |
| Längere Laufzeit | `Timeout` in Sekunden |
| Code mit eigenen Paketen | Zip in S3, dann `Code: {S3Bucket: …, S3Key: …}` |

## Prüfen
1. Name des Buckets im Reiter **Outputs** ablesen, `test.txt` hochladen.
2. Lambda → `bucket-lister` → Reiter **Test** → **Test**. Es kommt `"anzahl": 1`.

## Typische Fehler
- `InsufficientCapabilitiesException` → Häkchen aus Schritt 4 fehlt.
- `Unable to import module` → der Handler heisst hier immer `index.handler`.
- `AccessDenied` → `ListBucket` braucht die ARN des Buckets, `GetObject` die ARN mit `/*`.
- Log Group existiert schon → alte löschen oder anderen Stack-Namen nehmen.

## Aufräumen
Zuerst den Bucket leeren, dann den Stack löschen.

## Mehr dazu
[CloudFormation einfach erklärt](einfach-erklaert.md) · [Policy: Trust für Lambda](../../Policy/vertrauen/trust-lambda.md) · AWS: [Code in der Vorlage](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-properties-lambda-function-code.html), [Runtimes](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html)
