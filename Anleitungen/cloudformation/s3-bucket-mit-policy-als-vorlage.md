[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# S3-Bucket mit Bucket Policy als Vorlage

**Dienst:** CloudFormation, S3 · **Stichwörter:** bucket vorlage, AWS::S3::Bucket, AWS::S3::BucketPolicy, https erzwingen, versioning, lifecycle, verschlüsselung, public access block, template

## Ziel
Eine Vorlage für einen privaten, verschlüsselten Bucket. Alte Versionen verschwinden nach 30 Tagen, und nur HTTPS ist erlaubt.

## Schritte in der Konsole
1. Als `bucket.yaml` speichern:
   ```yaml
   AWSTemplateFormatVersion: "2010-09-09"
   Description: Privater Bucket, nur HTTPS
   Resources:
     Daten:
       Type: AWS::S3::Bucket
       Properties:
         BucketName: !Sub "firma-daten-${AWS::AccountId}"
         PublicAccessBlockConfiguration:
           BlockPublicAcls: true
           BlockPublicPolicy: true
           IgnorePublicAcls: true
           RestrictPublicBuckets: true
         BucketEncryption:
           ServerSideEncryptionConfiguration:
             - ServerSideEncryptionByDefault:
                 SSEAlgorithm: AES256
         VersioningConfiguration:
           Status: Enabled
         LifecycleConfiguration:
           Rules:
             - Id: alte-versionen-weg
               Status: Enabled
               NoncurrentVersionExpiration:
                 NoncurrentDays: 30

     DatenPolicy:
       Type: AWS::S3::BucketPolicy
       Properties:
         Bucket: !Ref Daten
         PolicyDocument:
           Version: "2012-10-17"
           Statement:
             - Sid: NurHttps
               Effect: Deny
               Principal: "*"
               Action: s3:*
               Resource:
                 - !GetAtt Daten.Arn
                 - !Sub "${Daten.Arn}/*"
               Condition:
                 Bool:
                   aws:SecureTransport: "false"
   Outputs:
     BucketName:
       Value: !Ref Daten
     BucketArn:
       Value: !GetAtt Daten.Arn
   ```
2. CloudFormation → **Create stack** → **With new resources (standard)** → **Upload a template file** → `bucket.yaml` → **Next**.
3. Stack name `daten-bucket` → **Next** → **Next** → **Submit**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Andere Frist | `NoncurrentDays` |
| Auch aktuelle Dateien löschen | in der Regel `ExpirationInDays: 90` ergänzen |
| Eigener Schlüssel (KMS) | `SSEAlgorithm: aws:kms` und `KMSMasterKeyID` |
| Keine alten Versionen | `VersioningConfiguration` und `LifecycleConfiguration` weglassen |
| Bucket beim Löschen behalten | [DeletionPolicy](deletion-policy-daten-behalten.md) |

## Prüfen
Bucket öffnen: Unter **Properties** steht Versioning auf **Enabled**. Unter **Permissions** steht die Policy mit `NurHttps`.

## Typische Fehler
- `already exists` → Name ist vergeben. `BucketName` ändern oder weglassen.
- Bucket nach einem Update leer → `BucketName` geändert, dann baut CloudFormation einen neuen.
- `DELETE_FAILED` → Bucket ist nicht leer.
- `Access Denied` bei einer öffentlichen Policy → der `PublicAccessBlock` verhindert sie.

## Aufräumen
S3 → Bucket → **Empty** (löscht auch alte Versionen), dann den Stack löschen.

## Mehr dazu
[CloudFormation einfach erklärt](einfach-erklaert.md) · [Policy: nur HTTPS](../../Policy/s3/s3-bucket-policy-nur-https.md) · AWS: [Bucket](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-s3-bucket.html), [BucketPolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-s3-bucketpolicy.html)
