[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Zertifikat mit CloudFormation anlegen

**Dienst:** ACM, CloudFormation · **Stichwörter:** acm, cloudformation, AWS::CertificateManager::Certificate, DomainValidationOptions, HostedZoneId, CREATE_IN_PROGRESS, stack hängt, automatisch validieren

## Ziel
Ein Stack fordert das Zertifikat an, trägt den CNAME in Route 53 ein und wartet auf **Issued**.

## Voraussetzungen
- Öffentliche Hosted Zone `example.com` im **selben Konto**. Sonst wartet der Stack, bis du den CNAME von Hand einträgst.
- Für CloudFront den Stack in `us-east-1` anlegen.
- Importieren kann CloudFormation keine Zertifikate.

## Schritte in der Konsole
1. Vorlage unten als `zertifikat.yaml` speichern.
2. CloudFormation → **Create stack** → **With new resources (standard)**.
3. **Upload a template file** → `zertifikat.yaml` → **Next**.
4. Stack name `zertifikat-shop`, `HostedZoneId` eintragen → **Next** → **Next** → **Submit**.
5. Warten auf **CREATE_COMPLETE**.

## Schritte mit der CLI
```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: Zertifikat mit DNS-Validierung ueber Route 53
Parameters:
  DomainName:
    Type: String
    Default: shop.example.com
  HostedZoneId:
    Type: AWS::Route53::HostedZone::Id
Resources:
  Zertifikat:
    Type: AWS::CertificateManager::Certificate
    Properties:
      DomainName: !Ref DomainName
      ValidationMethod: DNS
      DomainValidationOptions:
        - DomainName: !Ref DomainName
          HostedZoneId: !Ref HostedZoneId
      Tags:
        - Key: Name
          Value: !Ref DomainName
Outputs:
  ZertifikatArn:
    Value: !Ref Zertifikat
```
Als `zertifikat.yaml` speichern, dann:
```bash
REGION=eu-central-1
ZONE_ID=$(aws route53 list-hosted-zones-by-name --dns-name example.com \
  --query 'HostedZones[0].Id' --output text)
ZONE_ID=${ZONE_ID##*/}     # /hostedzone/ abschneiden

aws cloudformation deploy --region $REGION \
  --stack-name zertifikat-shop --template-file zertifikat.yaml \
  --parameter-overrides DomainName=shop.example.com HostedZoneId=$ZONE_ID
```
Mehrere Namen: `SubjectAlternativeNames` ergänzen und **jeden** Namen auch unter `DomainValidationOptions` mit `HostedZoneId` aufführen.

## Prüfen, ob es geht
```bash
CERT_ARN=$(aws cloudformation describe-stacks --region $REGION --stack-name zertifikat-shop \
  --query 'Stacks[0].Outputs[?OutputKey==`ZertifikatArn`].OutputValue' --output text)
aws acm describe-certificate --region $REGION --certificate-arn $CERT_ARN \
  --query Certificate.Status --output text
```
Erwartet: `ISSUED`.

## Typische Fehler
- Stack bleibt auf `CREATE_IN_PROGRESS` → Zone nicht zuständig oder im anderen Konto → CNAME von Hand eintragen, der Stack läuft dann weiter.
- Es kommt eine Mail statt eines CNAME → `ValidationMethod: DNS` fehlt, Standard ist E-Mail.
- Kein CNAME angelegt → `DomainName` unter `DomainValidationOptions` ist nicht genau gleich geschrieben.

## Aufräumen
```bash
# Zuerst das Zertifikat vom ALB, von CloudFront oder API Gateway lösen
aws cloudformation delete-stack --region $REGION --stack-name zertifikat-shop
aws cloudformation wait stack-delete-complete --region $REGION --stack-name zertifikat-shop

# Steht der CNAME noch in der Zone? Dann von Hand löschen
aws route53 list-resource-record-sets --hosted-zone-id $ZONE_ID \
  --query "ResourceRecordSets[?Type=='CNAME'].[Name,ResourceRecords[0].Value]" --output text
```

## Mehr dazu
- [AWS: AWS::CertificateManager::Certificate](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-certificatemanager-certificate.html)
- [Stack aus Vorlage erstellen](../cloudformation/stack-aus-vorlage-erstellen.md)
- [Fehlersuche: Pending validation](fehlersuche-pending-validation.md)
