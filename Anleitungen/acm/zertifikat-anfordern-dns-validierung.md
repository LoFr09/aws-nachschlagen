[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Zertifikat anfordern und per DNS über Route 53 validieren

**Dienst:** ACM · **Stichwörter:** acm, certificate manager, zertifikat, certificate, tls, ssl, https, dns validierung, dns validation, cname, route 53, us-east-1, pending validation, issued

## Ziel
Ein öffentliches Zertifikat für `shop.example.com` mit Status **Issued**, validiert über einen CNAME-Eintrag in Route 53.

## Voraussetzungen
- Öffentliche Hosted Zone für `example.com` in Route 53, die für die Domain tatsächlich zuständig ist.
- Richtige Region: Für CloudFront **muss** das Zertifikat in `us-east-1` liegen. Für einen Load Balancer oder API Gateway (regional) in der Region der Ressource, hier `eu-central-1`.

## Schritte in der Konsole
1. Oben rechts die Region wählen (für CloudFront: US East (N. Virginia) `us-east-1`).
2. Certificate Manager → Request a certificate. Fragt die Konsole nach der Art: öffentliches Zertifikat (public).
3. Abschnitt Domain names: `shop.example.com`. Weitere Namen nur, wenn verlangt, über «Add another name to this certificate» (z. B. `example.com`; `*.example.com` deckt `example.com` selbst nicht ab).
4. «Enable export» nicht anhaken. Validation method: DNS validation – recommended. Key algorithm Standard lassen. Request.
5. Zertifikat in der Liste öffnen (Status Pending validation).
6. Im Abschnitt Domains: **Create records in Route 53** → Create records. Es erscheint «Successfully created DNS records».
7. Warten, bis der Status auf Issued wechselt. Laut Doku kann Pending validation bis zu 30 Minuten stehen bleiben.

## Schritte mit der CLI
```bash
DOMAIN=shop.example.com
ZONE_NAME=example.com
CERT_REGION=us-east-1      # fuer CloudFront. Fuer ALB/API Gateway: eu-central-1

# 1. Zertifikat anfordern
CERT_ARN=$(aws acm request-certificate --domain-name $DOMAIN \
  --validation-method DNS --region $CERT_REGION \
  --query CertificateArn --output text)

# 2. CNAME-Daten holen (kann nach dem Anfordern ein paar Sekunden leer sein, dann wiederholen)
read REC_NAME REC_VALUE < <(aws acm describe-certificate --certificate-arn $CERT_ARN \
  --region $CERT_REGION \
  --query 'Certificate.DomainValidationOptions[0].ResourceRecord.[Name,Value]' --output text)
echo "$REC_NAME -> $REC_VALUE"

# 3. Hosted Zone finden. Id kommt als /hostedzone/XYZ zurueck, Praefix abschneiden
ZONE_ID=$(aws route53 list-hosted-zones-by-name --dns-name $ZONE_NAME --max-items 1 \
  --query 'HostedZones[0].Id' --output text)
ZONE_ID=${ZONE_ID##*/}
echo $ZONE_ID   # kontrollieren: gehoert die Zone wirklich zu example.com?

# 4. CNAME in Route 53 anlegen. UPSERT ist beim zweiten Lauf harmlos.
cat > acm-cname.json <<EOF
{
  "Changes": [{
    "Action": "UPSERT",
    "ResourceRecordSet": {
      "Name": "$REC_NAME",
      "Type": "CNAME",
      "TTL": 300,
      "ResourceRecords": [{ "Value": "$REC_VALUE" }]
    }
  }]
}
EOF
python3 -m json.tool acm-cname.json > /dev/null && echo "JSON ok"
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID --change-batch file://acm-cname.json

# 5. Warten, bis ausgestellt
aws acm wait certificate-validated --certificate-arn $CERT_ARN --region $CERT_REGION
```
Bei mehreren Namen im Zertifikat gibt es pro Name einen Eintrag in `DomainValidationOptions`. Dann Schritt 2 und 4 für jeden Index wiederholen.

## Prüfen, ob es geht
```bash
aws acm describe-certificate --certificate-arn $CERT_ARN --region us-east-1 \
  --query 'Certificate.[Status,DomainName,DomainValidationOptions[0].ValidationStatus]'
# erwartet: "ISSUED", "shop.example.com", "SUCCESS"
```
In der Konsole: Status Issued, Domains-Abschnitt zeigt Success.

## Typische Fehler
- Zertifikat erscheint in CloudFront nicht in der Auswahl → in der falschen Region angefordert → in `us-east-1` neu anfordern.
- Bleibt auf Pending validation → CNAME fehlt, steht in der falschen Hosted Zone oder die Zone ist für die Domain gar nicht zuständig → Eintrag und Name-Server der Domain prüfen.
- Name doppelt, z. B. `_abc.shop.example.com.example.com.` → bei einem fremden DNS-Anbieter, der die Zone selbst anhängt, den vollen Namen eingetippt → dort nur den vorderen Teil eintragen. In Route 53 mit dem obigen Befehl passiert das nicht.
- Status Validation timed out oder Failed → ACM versucht 72 Stunden lang zu validieren → Anfrage löschen, CNAME korrigieren, neu anfordern.
- «Create records in Route 53» fehlt oder ist grau → Route 53 ist nicht der DNS-Anbieter, dir fehlt Schreibrecht auf die Zone, oder der Name ist schon validiert.
- Zertifikat lässt sich nicht löschen → es hängt noch an einer Ressource (`InUseBy` in `describe-certificate`) → zuerst dort entfernen.

## Aufräumen
1. Zertifikat von CloudFront, ALB usw. lösen.
2. `aws acm delete-certificate --certificate-arn $CERT_ARN --region us-east-1`.
3. Den Validierungs-CNAME in Route 53 nur löschen, wenn kein anderes Zertifikat für denselben Namen ihn braucht. Solange er steht, erneuert ACM das Zertifikat automatisch.

## Passende Policys
- [../../Policy/acm/acm-zertifikat.md](../../Policy/acm/acm-zertifikat.md)
- [../../Policy/route53/route53-eintraege-aendern.md](../../Policy/route53/route53-eintraege-aendern.md)
