[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Zertifikat für CloudFront in us-east-1

**Dienst:** ACM, CloudFront · **Stichwörter:** acm, cloudfront, us-east-1, n. virginia, zertifikat fehlt in auswahl, falsche region, viewer certificate, custom ssl certificate, InvalidViewerCertificate, zweite region

## Ziel
Für `shop.example.com` gibt es schon ein Zertifikat in `eu-central-1`. CloudFront braucht eines in **us-east-1**. Du forderst es dort an und hängst es an die Distribution.

## Voraussetzungen
- Distribution existiert: [Distribution vor S3](../cloudfront/distribution-vor-privatem-s3-mit-oac.md).
- Hosted Zone `example.com` in Route 53.
- Der CNAME zur Validierung ist in allen Regionen gleich. Steht er schon, kommt kein neuer DNS-Eintrag dazu.

## Schritte in der Konsole
1. Oben rechts Region **US East (N. Virginia)** wählen.
2. Certificate Manager → **Request a certificate** → `shop.example.com` → **DNS validation – recommended** → **Request**.
3. Zertifikat öffnen. Bleibt es auf Pending validation: **Create records in Route 53** → **Create records**.
4. Warten auf **Issued**.
5. CloudFront → Distribution öffnen → Tab **General** → **Add a domain** → `shop.example.com` → **Next** → Zertifikat wählen → **Next** → **Add domains**.

## Schritte mit der CLI
```bash
DOMAIN=shop.example.com
DIST_ID=E1234567890ABC        # deine Distribution

# 1. In us-east-1 anfordern
CERT_ARN=$(aws acm request-certificate --region us-east-1 \
  --domain-name $DOMAIN --validation-method DNS \
  --query CertificateArn --output text)
sleep 15

# 2. CNAME eintragen. UPSERT schadet nicht, wenn er schon da ist
read REC_NAME REC_VALUE < <(aws acm describe-certificate --region us-east-1 \
  --certificate-arn $CERT_ARN --output text \
  --query 'Certificate.DomainValidationOptions[0].ResourceRecord.[Name,Value]')
ZONE_ID=$(aws route53 list-hosted-zones-by-name --dns-name example.com \
  --query 'HostedZones[0].Id' --output text)
cat > cname.json <<EOF
{ "Changes": [ { "Action": "UPSERT", "ResourceRecordSet": {
    "Name": "$REC_NAME", "Type": "CNAME", "TTL": 300,
    "ResourceRecords": [ { "Value": "$REC_VALUE" } ] } } ] }
EOF
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID --change-batch file://cname.json

# 3. Warten
aws acm wait certificate-validated --certificate-arn $CERT_ARN --region us-east-1

# 4. Aktuelle Konfiguration der Distribution sichern
aws cloudfront get-distribution-config --id $DIST_ID --query DistributionConfig > cfg-alt.json

# 5. Domain und Zertifikat eintragen
python3 - "$DOMAIN" "$CERT_ARN" <<'EOF'
import json, sys
domain, cert = sys.argv[1:3]
c = json.load(open("cfg-alt.json"))
namen = c.get("Aliases", {}).get("Items", [])
if domain not in namen:
    namen.append(domain)
c["Aliases"] = {"Quantity": len(namen), "Items": namen}
c["ViewerCertificate"] = {"ACMCertificateArn": cert,
    "SSLSupportMethod": "sni-only", "MinimumProtocolVersion": "TLSv1.2_2021"}
json.dump(c, open("cfg-neu.json", "w"), indent=2)
EOF

# 6. Zurückschreiben
ETAG=$(aws cloudfront get-distribution-config --id $DIST_ID --query ETag --output text)
aws cloudfront update-distribution --id $DIST_ID --if-match $ETAG \
  --distribution-config file://cfg-neu.json > /dev/null
aws cloudfront wait distribution-deployed --id $DIST_ID
```
Damit `shop.example.com` auf CloudFront zeigt, fehlt noch der Alias-Eintrag: [Eigene Domain an die Distribution](../cloudfront/eigene-domain-mit-acm-zertifikat.md), Schritt 4.

## Prüfen, ob es geht
```bash
DIST_DOMAIN=$(aws cloudfront get-distribution --id $DIST_ID \
  --query Distribution.DomainName --output text)
openssl s_client -connect $DIST_DOMAIN:443 -servername $DOMAIN </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -enddate
```
Erwartet: `subject` mit `CN` = `shop.example.com`. Geht auch, bevor der DNS-Eintrag steht.

## Typische Fehler
- Zertifikat fehlt in der Auswahl → falsche Region oder nicht **Issued** → in `us-east-1` anfordern.
- `InvalidViewerCertificate` → Zertifikat aus falscher Region oder Name passt nicht → ARN muss `:us-east-1:` enthalten.
- `describe-certificate` findet nichts → `--region us-east-1` vergessen.
- `PreconditionFailed` → ETag veraltet → Schritt 6 ganz wiederholen.

## Aufräumen
```bash
# 1. Alte Konfiguration zurück
ETAG=$(aws cloudfront get-distribution-config --id $DIST_ID --query ETag --output text)
aws cloudfront update-distribution --id $DIST_ID --if-match $ETAG \
  --distribution-config file://cfg-alt.json > /dev/null
aws cloudfront wait distribution-deployed --id $DIST_ID

# 2. Zertifikat löschen
aws acm delete-certificate --certificate-arn $CERT_ARN --region us-east-1
rm cname.json cfg-alt.json cfg-neu.json
```
Den CNAME stehen lassen, solange das Zertifikat in `eu-central-1` lebt.

## Mehr dazu
- [AWS: DNS validation (CNAME gilt in jeder Region)](https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html)
- [Zertifikat finden und Verwendung anzeigen](zertifikat-finden-und-verwendung-anzeigen.md)
- [Policy: Zertifikat anfordern](../../Policy/acm/acm-zertifikat.md)
