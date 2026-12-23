[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Validierung per E-Mail (wird eingestellt) und Wechsel auf DNS

**Dienst:** ACM · **Stichwörter:** acm, email validation, e-mail validierung, eingestellt, deprecated, admin@, postmaster@, wechsel auf dns, update-certificate-options, list-certificate-domain-validations, resend-validation-email, No Available Contacts

## Ziel
**AWS STELLT DIE E-MAIL-VALIDIERUNG EIN. Neue Zertifikate nur noch mit DNS anfordern.**

- Ab 31. März 2027: keine neuen Zertifikate mit E-Mail-Validierung.
- Ab 30. September 2027: bestehende werden nicht mehr erneuert.

Neues Zertifikat: [per DNS validieren](zertifikat-anfordern-dns-validierung.md) oder [CNAME im fremden DNS](validierung-mit-cname-in-fremdem-dns.md). Hier stellst du ein **bestehendes** E-Mail-Zertifikat auf DNS um. Die ARN bleibt gleich, ALB und CloudFront laufen weiter.

## Voraussetzungen
- Zertifikat mit E-Mail-Validierung, Status **Issued**.
- Schreibrecht im DNS der Domain, hier Route 53.
- Du hast 72 Stunden, um die CNAMEs einzutragen. Danach bleibt das Zertifikat bei E-Mail und du startest neu.

## Schritte in der Konsole
1. Certificate Manager → Filter **Validation method = Email** und **Type = Amazon Issued**.
2. Zertifikat öffnen → **Update validation method**.
3. Oben **View DNS records** wählen.
4. **Create records in Route 53** und bestätigen. Anderer DNS-Anbieter: CSV herunterladen und die CNAMEs dort eintragen.

## Schritte mit der CLI
```bash
REGION=eu-central-1

# 1. E-Mail-Zertifikate finden
aws acm search-certificates --region $REGION \
  --filter-statement '{"Filter":{"AcmCertificateMetadataFilter":{"ValidationMethod":"EMAIL"}}}' \
  --query 'Results[].[CertificateArn,X509Attributes.Subject.CommonName]' --output text

# 2. ARN aus Schritt 1 einsetzen
CERT_ARN=arn:aws:acm:eu-central-1:111122223333:certificate/11111111-2222-3333-4444-555555555555

# 3. Auf DNS umstellen
aws acm update-certificate-options --region $REGION \
  --certificate-arn $CERT_ARN --options ValidationMethod=DNS

# 4. CNAMEs holen
aws acm list-certificate-domain-validations --region $REGION --certificate-arn $CERT_ARN \
  --query 'DomainValidationSummaryList[].RequestedValidationConfiguration.ValidationChallenge.DnsValidationChallenge.ResourceRecord.[Name,Value]' \
  --output text | sort -u > cnames.txt
cat cnames.txt

# 5. In Route 53 eintragen
python3 - <<'EOF'
import json
aenderungen = []
for zeile in open("cnames.txt"):
    name, wert = zeile.split()
    aenderungen.append({"Action": "UPSERT", "ResourceRecordSet": {
        "Name": name, "Type": "CNAME", "TTL": 300,
        "ResourceRecords": [{"Value": wert}]}})
json.dump({"Changes": aenderungen}, open("cnames.json", "w"), indent=2)
EOF
ZONE_ID=$(aws route53 list-hosted-zones-by-name --dns-name example.com \
  --query 'HostedZones[0].Id' --output text)
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID \
  --change-batch file://cnames.json
```

## Prüfen, ob es geht
```bash
aws acm list-certificate-domain-validations --region $REGION --certificate-arn $CERT_ARN \
  --query 'DomainValidationSummaryList[].[DomainName,ActiveValidationConfiguration.ValidationMethod]' \
  --output text
```
Erwartet: hinter jeder Domain steht `DNS`. Solange `EMAIL` dort steht, läuft der Wechsel noch.

## Typische Fehler
- `cnames.txt` ist leer → ein paar Sekunden warten, Schritt 4 wiederholen.
- Nach 72 Stunden immer noch `EMAIL` → CNAME fehlte oder war falsch → korrigieren und Schritt 3 wiederholen.
- Keine Bestätigungsmail bei einem alten Zertifikat → sie geht nur an `admin@`, `administrator@`, `hostmaster@`, `postmaster@` und `webmaster@` der Domain → Spam prüfen, besser auf DNS wechseln.
- `No Available Contacts` → die Domain hat keinen MX-Eintrag → DNS-Validierung nehmen.

## Aufräumen
```bash
rm cnames.txt cnames.json
```
Die CNAMEs **stehen lassen**. ACM braucht sie für jede Erneuerung.

## Mehr dazu
- [AWS Security Blog: Termine der Einstellung](https://aws.amazon.com/blogs/security/aws-certificate-manager-will-discontinue-email-validation-to-prove-domain-validation-for-certificates/)
- [AWS: Email validation](https://docs.aws.amazon.com/acm/latest/userguide/email-validation.html)
- [AWS: Probleme mit E-Mail-Validierung und Wechsel](https://docs.aws.amazon.com/acm/latest/userguide/troubleshooting-email-validation.html)
