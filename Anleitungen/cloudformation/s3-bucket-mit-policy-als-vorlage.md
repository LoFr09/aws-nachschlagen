[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# S3-Bucket mit Bucket Policy als Vorlage

**Dienst:** CloudFormation, S3 · **Stichwörter:** bucket vorlage, AWS::S3::Bucket, AWS::S3::BucketPolicy, https erzwingen, versioning, lifecycle, verschlüsselung, public access block, template

## Ziel
Ein privater, verschlüsselter Bucket mit Versioning, Lifecycle-Regel und einer Policy, die nur HTTPS erlaubt.

## Voraussetzungen
Keine.

## Schritte in der Konsole
1. Vorlage unten als `bucket.yaml` speichern.
2. CloudFormation → **Create stack** → **With new resources (standard)**.
3. **Upload a template file** → `bucket.yaml` → **Next**.
4. Stack name `daten-bucket` → **Next** → **Next** → **Submit**.
5. Name des Buckets steht im Reiter **Outputs**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
cat > bucket.yaml <<'EOF'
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
EOF
aws cloudformation deploy --stack-name daten-bucket --template-file bucket.yaml
```

## Prüfen, ob es geht
```bash
BUCKET=$(aws cloudformation describe-stacks --stack-name daten-bucket \
  --query "Stacks[0].Outputs[?OutputKey=='BucketName'].OutputValue" --output text)
echo hallo > test.txt
aws s3 cp test.txt s3://$BUCKET/test.txt
aws s3 ls s3://$BUCKET/ --endpoint-url http://s3.$AWS_REGION.amazonaws.com
```
Erwartet: Upload klappt (HTTPS). Der letzte Befehl mit HTTP endet mit `AccessDenied`.

## Typische Fehler
- `already exists` → Bucket-Name ist weltweit vergeben. `BucketName` ändern oder weglassen, dann wählt CloudFormation einen Namen.
- `DELETE_FAILED` → Bucket ist nicht leer, siehe Aufräumen.
- Bucket wird beim Update ersetzt → `BucketName` geändert. Der neue ist leer.
- `Access Denied` beim Setzen einer öffentlichen Policy → der Public Access Block verhindert sie.

## Aufräumen
Zuerst alle Versionen löschen, sonst bleibt der Bucket stehen:
```bash
for ART in Versions DeleteMarkers; do
  aws s3api list-object-versions --bucket $BUCKET \
    --query "$ART[].[Key,VersionId]" --output text \
    | while IFS=$'\t' read -r KEY VID; do
        [ -n "$VID" ] && aws s3api delete-object --bucket $BUCKET --key "$KEY" --version-id "$VID"
      done
done
aws cloudformation delete-stack --stack-name daten-bucket
aws cloudformation wait stack-delete-complete --stack-name daten-bucket
```

## Mehr dazu
- AWS: [AWS::S3::Bucket](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-s3-bucket.html), [AWS::S3::BucketPolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-s3-bucketpolicy.html)
- [Bucket beim Löschen behalten](deletion-policy-daten-behalten.md)
- [Policy: nur HTTPS](../../Policy/s3/s3-bucket-policy-nur-https.md)
