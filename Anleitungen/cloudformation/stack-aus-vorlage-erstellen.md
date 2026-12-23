[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Stack aus einer Vorlage erstellen (Beispiel: privater S3-Bucket)

**Dienst:** CloudFormation · **Stichwörter:** cloudformation, cfn, stack, create-stack, template, vorlage, yaml, s3 bucket, upload a template file, deploy, rollback, create_failed, stack events, outputs

## Ziel

Eine CloudFormation-Vorlage (YAML) hochladen und daraus einen Stack bauen. Beispiel: ein privater, versionierter, verschlüsselter Bucket `firma-reports`.

## Voraussetzungen

Die Vorlage liegt als Datei auf dem Rechner, z. B. `bucket.yaml` (siehe unten). Bucket-Namen sind weltweit eindeutig, `firma-reports` ist nur ein Beispiel.

Beispielvorlage `bucket.yaml`:

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: Privater S3-Bucket fuer Reports

Resources:
  ReportBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: firma-reports
      VersioningConfiguration:
        Status: Enabled
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true
      BucketEncryption:
        ServerSideEncryptionConfiguration:
          - ServerSideEncryptionByDefault:
              SSEAlgorithm: AES256
      Tags:
        - Key: Projekt
          Value: reports

Outputs:
  BucketName:
    Description: Name des Buckets
    Value: !Ref ReportBucket
  BucketArn:
    Description: ARN des Buckets
    Value: !GetAtt ReportBucket.Arn
```

`!Ref` auf einen Bucket gibt den Namen zurück, `!GetAtt ReportBucket.Arn` die ARN. Einrückung nur mit Leerzeichen, nie mit Tabs.

## Schritte in der Konsole

1. CloudFormation öffnen, Region oben prüfen (`eu-central-1`).
2. **Stacks** → **Create stack** → **With new resources (standard)**.
3. **Prerequisite - Prepare template**: **Choose an existing template**. **Specify template**: **Upload a template file**, **Choose file**, `bucket.yaml` wählen. **Next**. CloudFormation prüft dabei die Syntax.
4. **Stack name**: z. B. `firma-reports-stack` (nur Buchstaben, Zahlen, Bindestriche, mit Buchstabe am Anfang). Parameter ausfüllen, falls die Vorlage welche hat. **Next**.
5. **Configure stack options**: Tags, Rollback-Verhalten (**Stack failure options**), Termination protection. Für den Anfang Standard lassen. **Next**.
6. Erstellt die Vorlage IAM-Ressourcen: bei **Capabilities** **I acknowledge that this template may create IAM resources** ankreuzen.
7. **Review and create** prüfen, **Submit**.
8. Reiter **Events** beobachten, bis der Stack `CREATE_COMPLETE` ist. Reiter **Outputs** zeigt die Ausgaben, **Resources** die angelegten Ressourcen.

## Schritte mit der CLI

```bash
# 1. Stack erstellen
aws cloudformation create-stack \
  --stack-name firma-reports-stack \
  --template-body file://bucket.yaml \
  --tags Key=Projekt,Value=reports
# Bei IAM-Ressourcen in der Vorlage zusaetzlich: --capabilities CAPABILITY_IAM
# Bei IAM-Ressourcen mit festem Namen:          --capabilities CAPABILITY_NAMED_IAM

# 2. Warten, bis fertig (bricht mit Fehler ab, wenn der Stack scheitert)
aws cloudformation wait stack-create-complete --stack-name firma-reports-stack

# 3. Outputs lesen
aws cloudformation describe-stacks --stack-name firma-reports-stack \
  --query 'Stacks[0].Outputs[].[OutputKey,OutputValue]' --output table
```

Alternative in einem Schritt: `deploy` legt den Stack an oder aktualisiert ihn, wenn es ihn schon gibt.

```bash
aws cloudformation deploy \
  --template-file bucket.yaml \
  --stack-name firma-reports-stack \
  --tags Projekt=reports
```

## Prüfen, ob es geht

```bash
aws cloudformation describe-stacks --stack-name firma-reports-stack --query 'Stacks[0].StackStatus'
# erwartet: "CREATE_COMPLETE"

aws cloudformation describe-stack-resources --stack-name firma-reports-stack \
  --query 'StackResources[].[LogicalResourceId,ResourceType,PhysicalResourceId,ResourceStatus]' --output table

aws s3api get-bucket-versioning --bucket firma-reports
# erwartet: "Status": "Enabled"
```

## Typische Fehler

- Stack endet in `ROLLBACK_COMPLETE` → eine Ressource liess sich nicht anlegen → Reiter **Events** bzw. CLI unten: die erste Zeile mit `CREATE_FAILED` und ihr Grund zeigen die Ursache. Danach Vorlage korrigieren, den gescheiterten Stack löschen und neu erstellen.
  ```bash
  aws cloudformation describe-stack-events --stack-name firma-reports-stack \
    --query "StackEvents[?ResourceStatus=='CREATE_FAILED'].[LogicalResourceId,ResourceStatusReason]" --output table
  ```
- Bucket-Name schon vergeben → Bucket-Namen sind weltweit eindeutig → anderen Namen oder `BucketName` weglassen, dann vergibt CloudFormation einen.
- Erstellen wird abgelehnt, die Meldung nennt `CAPABILITY_IAM` oder `CAPABILITY_NAMED_IAM` → Vorlage hat IAM-Ressourcen → `--capabilities CAPABILITY_IAM` oder `CAPABILITY_NAMED_IAM` bzw. Häkchen in der Konsole.
- Vorlage wird abgelehnt → YAML-Einrückung falsch (Tabs, Liste ohne `-`) oder Eigenschaft falsch geschrieben → vor dem Hochladen prüfen, z. B. mit `aws cloudformation validate-template --template-body file://bucket.yaml` (prüft die Syntax, nicht ob die Ressourcen klappen).
- Ressource in der Konsole von Hand geändert → der Stack weiss nichts davon (Drift): [drift-erkennen.md](drift-erkennen.md).

## Aufräumen

Stack löschen, dann löscht CloudFormation alle Ressourcen darin: [stack-loeschen.md](stack-loeschen.md). Ein Bucket mit Inhalt muss vorher geleert werden.

## Passende Policys

- [../../Policy/s3/s3-bucket-policy-nur-https.md](../../Policy/s3/s3-bucket-policy-nur-https.md)
- [../../Policy/iam/iam-passrole.md](../../Policy/iam/iam-passrole.md)
- [../../Policy/grundlagen/verwaltete-policys.md](../../Policy/grundlagen/verwaltete-policys.md)
