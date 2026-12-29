[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Stack aus einer Vorlage erstellen (Beispiel: privater S3-Bucket)

**Dienst:** CloudFormation · **Stichwörter:** cloudformation, cfn, stack, create-stack, template, vorlage, yaml, s3 bucket, upload a template file, deploy, rollback, create_failed, stack events, outputs

## Ziel
Eine Vorlage ist ein Bauplan. Du lädst sie hoch und AWS baut daraus einen Stack. Beispiel: ein privater S3-Bucket.

## Schritte in der Konsole
1. Text als `bucket.yaml` speichern. Den Bucket-Namen ändern, er ist weltweit einmalig:
   ```yaml
   AWSTemplateFormatVersion: "2010-09-09"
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
   Outputs:
     BucketName:
       Value: !Ref ReportBucket
   ```
2. CloudFormation → Region prüfen → **Stacks** → **Create stack** → **With new resources (standard)**.
3. **Choose an existing template** → **Upload a template file** → **Choose file** → `bucket.yaml` → **Next**.
4. **Stack name** `firma-reports-stack`. Parameter ausfüllen, falls es welche gibt → **Next**.
5. Kommt **I acknowledge that this template may create IAM resources**: ankreuzen.
6. **Next** → **Submit**.
7. Reiter **Events** ansehen, bis `CREATE_COMPLETE` kommt.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Vorlage liegt in S3 | **Amazon S3 URL** statt hochladen |
| Tags für alles | auf der Seite **Configure stack options** |
| Schutz vor dem Löschen | dort **Termination protection** einschalten |
| Bei Fehlern nichts löschen | dort **Preserve successfully provisioned resources** |

## Prüfen
Reiter **Outputs** zeigt den Namen, **Resources** den Bucket.

## Typische Fehler
- `ROLLBACK_COMPLETE` → unter **Events** das älteste `CREATE_FAILED` lesen, Vorlage korrigieren, Stack löschen und neu erstellen.
- Bucket-Name vergeben → anderen nehmen oder `BucketName` weglassen.
- Vorlage abgelehnt → Einrückung prüfen. Nur Leerzeichen, keine Tabs.

## Aufräumen
Stack löschen, alles darin geht mit. Einen vollen Bucket zuerst leeren: [Stack löschen](stack-loeschen.md).

## Mehr dazu
[CloudFormation einfach erklärt](einfach-erklaert.md) · [Fehlersuche](fehlersuche-rollback.md) · [AWS: Stack erstellen](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-create-stack.html)
