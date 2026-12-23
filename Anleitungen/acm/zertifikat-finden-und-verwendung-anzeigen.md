[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Zertifikat finden und anzeigen, wo es verwendet wird

**Dienst:** ACM · **Stichwörter:** acm, suchen, liste, InUseBy, in use, verwendung, search-certificates, list-certificates, zertifikat fehlt, alle regionen, unbenutzt, ecdsa wird nicht angezeigt

## Ziel
Zertifikat zu einer Domain finden, sehen welche Ressource es benutzt, und unbenutzte auflisten.

## Voraussetzungen
Leserechte auf ACM: `acm:SearchCertificates`, `acm:ListCertificates`, `acm:DescribeCertificate`.

## Schritte in der Konsole
1. Region oben rechts wählen. Jede Region hat ihre eigene Liste.
2. Certificate Manager → in der Filterleiste nach dem Namen suchen.
3. Spalte **In use?** ansehen.
4. Zertifikat öffnen → die Seite zeigt Domains, Ablauf (**Not after**) und die verbundenen Ressourcen.

## Schritte mit der CLI
```bash
REGION=eu-central-1

# 1. Nach Domain suchen
aws acm search-certificates --region $REGION \
  --filter-statement '{"Filter":{"X509AttributeFilter":{"SubjectAlternativeName":{"DnsName":{"Value":"example.com","ComparisonOperator":"CONTAINS"}}}}}' \
  --query 'Results[].[CertificateArn,X509Attributes.Subject.CommonName,CertificateMetadata.AcmCertificateMetadata.Status,CertificateMetadata.AcmCertificateMetadata.InUse]' \
  --output table

# 2. ARN einsetzen, Verwendung anzeigen
CERT_ARN=arn:aws:acm:eu-central-1:111122223333:certificate/11111111-2222-3333-4444-555555555555
aws acm describe-certificate --region $REGION --certificate-arn $CERT_ARN \
  --query 'Certificate.{Name:DomainName,Status:Status,Ablauf:NotAfter,Verwendet:InUseBy}'

# 3. Unbenutzte Zertifikate
aws acm search-certificates --region $REGION \
  --filter-statement '{"Filter":{"AcmCertificateMetadataFilter":{"InUse":false}}}' \
  --query 'Results[].[CertificateArn,X509Attributes.Subject.CommonName]' --output text

# 4. Bald ablaufende zuerst
aws acm search-certificates --region $REGION --sort-by NOT_AFTER --sort-order ASCENDING \
  --query 'Results[].[X509Attributes.NotAfter,X509Attributes.Subject.CommonName]' --output text

# 5. Alle Regionen durchsuchen
for R in $(aws ec2 describe-regions --query 'Regions[].RegionName' --output text); do
  aws acm search-certificates --region $R \
    --query 'Results[].[CertificateArn,X509Attributes.Subject.CommonName]' --output text
done
```

## Prüfen, ob es geht
Schritt 2 zeigt unter `Verwendet` die ARN der Ressource:

| ARN enthält | Ressource |
|---|---|
| `:elasticloadbalancing:` | Load Balancer |
| `:cloudfront:` | Distribution |
| leer `[]` | nicht verwendet |

## Typische Fehler
- Zertifikat fehlt → falsche Region → CloudFront-Zertifikate liegen in `us-east-1`.
- `list-certificates` zeigt weniger → es liefert ohne Filter nur RSA 1024 und 2048 → `search-certificates` benutzen.
- `aws: error: argument operation: Invalid choice` bei `search-certificates` → AWS CLI zu alt → aktualisieren.
- Status ist nicht aktuell → Änderungen brauchen Zeit, laut AWS bis zu mehreren Stunden.

## Aufräumen
Nichts, es wurde nur gelesen.

## Mehr dazu
- [AWS: Zertifikate suchen](https://docs.aws.amazon.com/acm/latest/userguide/gs-acm-list.html)
- [AWS: Details eines Zertifikats](https://docs.aws.amazon.com/acm/latest/userguide/gs-acm-describe.html)
- [Zertifikat löschen trotz In use](zertifikat-loeschen-trotz-in-use.md)
