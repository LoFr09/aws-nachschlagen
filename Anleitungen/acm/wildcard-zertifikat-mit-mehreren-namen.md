[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Wildcard-Zertifikat mit mehreren Namen

**Dienst:** ACM · **Stichwörter:** acm, wildcard, stern, *.example.com, san, subject alternative name, mehrere domains, apex, request-certificate, dns validierung, cname, InvalidChangeBatch

## Ziel
Ein Zertifikat für `example.com`, `*.example.com` und `*.api.example.com`, Status **Issued**.

## Voraussetzungen
- Öffentliche Hosted Zone `example.com` in Route 53.
- Region der Ressource wählen: ALB und API Gateway = `eu-central-1`, CloudFront = `us-east-1`.
- Der Stern deckt nur **eine** Ebene ab. `*.example.com` gilt für `www.example.com`, nicht für `example.com` und nicht für `v1.api.example.com`.

## Schritte in der Konsole
1. Certificate Manager → **Request a certificate** → öffentliches Zertifikat.
2. **Domain names**: `example.com`.
3. **Add another name to this certificate**: `*.example.com`.
4. Nochmals **Add another name to this certificate**: `*.api.example.com`.
5. **DNS validation – recommended** wählen → **Request**.
6. Zertifikat öffnen → **Create records in Route 53** → **Create records**.
7. Warten, bis der Status **Issued** ist.

## Schritte mit der CLI
```bash
REGION=eu-central-1

# 1. Anfordern
CERT_ARN=$(aws acm request-certificate --region $REGION \
  --domain-name example.com \
  --subject-alternative-names '*.example.com' '*.api.example.com' \
  --validation-method DNS --query CertificateArn --output text)

# 2. CNAMEs holen. sort -u, weil example.com und *.example.com denselben CNAME haben
sleep 15
aws acm describe-certificate --certificate-arn $CERT_ARN --region $REGION \
  --query 'Certificate.DomainValidationOptions[].ResourceRecord.[Name,Value]' \
  --output text | sort -u > cnames.txt
cat cnames.txt    # erwartet: 2 Zeilen. Sonst Schritt 2 wiederholen

# 3. Datei für Route 53 bauen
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

# 4. In Route 53 eintragen
ZONE_ID=$(aws route53 list-hosted-zones-by-name --dns-name example.com \
  --query 'HostedZones[0].Id' --output text)
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID \
  --change-batch file://cnames.json

# 5. Warten
aws acm wait certificate-validated --certificate-arn $CERT_ARN --region $REGION
```

## Prüfen, ob es geht
```bash
aws acm describe-certificate --certificate-arn $CERT_ARN --region $REGION \
  --query 'Certificate.[Status,SubjectAlternativeNames]'
```
Erwartet: `ISSUED` und alle drei Namen.

## Typische Fehler
- Route 53 lehnt die Änderung ab (`InvalidChangeBatch`) → derselbe CNAME steht zweimal in der Datei → `sort -u` benutzen.
- Browser warnt bei `example.com` → nur `*.example.com` angefordert → `example.com` als eigenen Namen dazunehmen.
- Name vergessen → ein ausgestelltes Zertifikat lässt sich nicht ergänzen → neu anfordern und [tauschen](zertifikat-am-alb-tauschen.md).

## Aufräumen
```bash
# Zuerst vom ALB, von CloudFront oder API Gateway lösen, dann:
aws acm delete-certificate --certificate-arn $CERT_ARN --region $REGION

# CNAMEs nur löschen, wenn kein anderes Zertifikat sie braucht
sed 's/UPSERT/DELETE/' cnames.json > cnames-weg.json
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID \
  --change-batch file://cnames-weg.json
rm cnames.txt cnames.json cnames-weg.json
```

## Mehr dazu
- [AWS: Eigenschaften öffentlicher Zertifikate](https://docs.aws.amazon.com/acm/latest/userguide/acm-certificate-characteristics.html)
- [AWS: DNS validation](https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html)
- [Ein Name, per DNS validiert](zertifikat-anfordern-dns-validierung.md)
- [Policy: Einträge in Route 53 ändern](../../Policy/route53/route53-eintraege-aendern.md)
