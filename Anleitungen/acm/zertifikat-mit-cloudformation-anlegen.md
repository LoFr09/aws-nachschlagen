[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Zertifikat mit CloudFormation anlegen

**Dienst:** ACM, CloudFormation · **Stichwörter:** acm, cloudformation, AWS::CertificateManager::Certificate, DomainValidationOptions, HostedZoneId, CREATE_IN_PROGRESS, stack hängt, automatisch validieren

## Ziel
Eine Vorlage (Datei für CloudFormation) macht alles: Zertifikat anfordern, DNS-Eintrag setzen, warten bis **Issued**.

## Voraussetzungen
Öffentliche Zone `example.com` in Route 53, im **selben Konto**. Für CloudFront den Stack in `us-east-1` anlegen.

## Schritte in der Konsole
1. Text unten als `zertifikat.yaml` speichern.
2. CloudFormation → **Create stack** → **With new resources (standard)**.
3. **Upload a template file** → Datei wählen → **Next**.
4. Stack name `zertifikat-shop`, bei `HostedZoneId` deine Zone eintragen → **Next** → **Next** → **Submit**.
5. Warten auf **CREATE_COMPLETE**.

```yaml
AWSTemplateFormatVersion: "2010-09-09"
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
Outputs:
  ZertifikatArn:
    Value: !Ref Zertifikat
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| andere Domain | `DomainName` beim Anlegen |
| mehrere Namen | `SubjectAlternativeNames` ergänzen und **jeden** Namen auch unter `DomainValidationOptions` |
| Zertifikat importieren | geht nicht mit CloudFormation |

## Prüfen
Stack → **Outputs** zeigt die ARN (voller Name). In ACM ist der Status **Issued**.

## Typische Fehler
- Bleibt auf `CREATE_IN_PROGRESS` → Zone nicht zuständig oder in anderem Konto. CNAME (DNS-Eintrag) [von Hand eintragen](validierung-mit-cname-in-fremdem-dns.md), dann läuft er weiter.
- Kein DNS-Eintrag → Name an beiden Stellen genau gleich schreiben.
- Mail statt DNS → `ValidationMethod: DNS` fehlt.

## Aufräumen
Zertifikat vom Dienst lösen, Stack löschen. Bleibt der CNAME in der Zone, von Hand löschen.

## Mehr dazu
[ACM einfach erklärt](einfach-erklaert.md) · [Stack erstellen](../cloudformation/stack-aus-vorlage-erstellen.md) · [AWS: Vorlage](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-certificatemanager-certificate.html)
