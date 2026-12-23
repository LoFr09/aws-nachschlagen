[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Eigene Domain für eine HTTP API

**Dienst:** API Gateway, ACM, Route 53 · **Stichwörter:** custom domain name, eigene domain, api.example.com, api mapping, base path, alias record, regional, zertifikat, disable execute-api endpoint, 403, 404

## Ziel
Die HTTP API `bestellungen-api` ist unter `https://api.example.com/bestellungen` erreichbar.

## Voraussetzungen
- HTTP API mit Stage `$default`: [HTTP API mit Lambda](http-api-mit-lambda.md).
- Zertifikat für `api.example.com`, **Issued**, in **derselben Region** wie die API: [anfordern](../acm/zertifikat-anfordern-dns-validierung.md).
- Hosted Zone `example.com` in Route 53.

## Schritte in der Konsole
1. API Gateway → **Custom domain names** → **Create**.
2. **Domain name** `api.example.com`.
3. **Routing mode**: **API mappings only**. Routing rules gehen mit HTTP APIs nicht.
4. **API endpoint type** **Regional**, Zertifikat wählen → **Create**.
5. **API mappings** → **Configure API mappings** → **Add new mapping**.
6. API `bestellungen-api`, Stage `$default`, Path leer → **Save**.
7. Route 53 → `example.com` → **Create record** → Name `api`, Typ **A**, **Alias** an.
8. Ziel **Alias to API Gateway API** → Region → die Domain → **Create records**.

## Schritte mit der CLI
```bash
REGION=eu-central-1
DOMAIN=api.example.com
API_ID=$(aws apigatewayv2 get-apis \
  --query "Items[?Name=='bestellungen-api'].ApiId" --output text)

# 1. Zertifikat finden und kontrollieren
CERT_ARN=$(aws acm list-certificates --region $REGION --certificate-statuses ISSUED \
  --query "CertificateSummaryList[?DomainName=='$DOMAIN'] | [0].CertificateArn" --output text)
echo $CERT_ARN     # bei None: kein passendes Zertifikat in dieser Region

# 2. Domain anlegen
aws apigatewayv2 create-domain-name --domain-name $DOMAIN \
  --domain-name-configurations CertificateArn=$CERT_ARN,EndpointType=REGIONAL,SecurityPolicy=TLS_1_2

# 3. Domain auf API und Stage zeigen lassen
MAP_ID=$(aws apigatewayv2 create-api-mapping --domain-name $DOMAIN \
  --api-id $API_ID --stage '$default' --query ApiMappingId --output text)

# 4. Alias in Route 53
read ZIEL ZIEL_ZONE < <(aws apigatewayv2 get-domain-name --domain-name $DOMAIN --output text \
  --query 'DomainNameConfigurations[0].[ApiGatewayDomainName,HostedZoneId]')
ZONE_ID=$(aws route53 list-hosted-zones-by-name --dns-name example.com \
  --query 'HostedZones[0].Id' --output text)
cat > alias.json <<EOF
{ "Changes": [ { "Action": "UPSERT", "ResourceRecordSet": {
    "Name": "$DOMAIN", "Type": "A",
    "AliasTarget": { "HostedZoneId": "$ZIEL_ZONE", "DNSName": "$ZIEL",
      "EvaluateTargetHealth": false } } } ] }
EOF
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID --change-batch file://alias.json
```
Optional die alte Adresse `….execute-api.…` abschalten:
```bash
aws apigatewayv2 update-api --api-id $API_ID --disable-execute-api-endpoint
```

## Prüfen, ob es geht
```bash
aws apigatewayv2 get-domain-name --domain-name $DOMAIN \
  --query 'DomainNameConfigurations[0].DomainNameStatus' --output text
# erwartet: AVAILABLE
dig +short $DOMAIN
curl -i https://$DOMAIN/bestellungen
# erwartet: 200, ohne Zertifikatsfehler
```

## Typische Fehler
- Zertifikat fehlt in der Auswahl → liegt in `us-east-1` statt in der Region der API.
- `{"message":"Not Found"}` → Stage steht im Pfad oder Mapping falsch → bei leerem Path nur `/bestellungen` aufrufen.
- `403` auf der alten Adresse → sie ist abgeschaltet → `https://api.example.com` benutzen.
- `curl` findet den Host nicht → Alias fehlt oder DNS noch im Cache → `dig` wiederholen.
- Alias zeigt auf `….execute-api.…` der API → falsch, Ziel ist der Name `d-….execute-api.…` der Domain.

## Aufräumen
```bash
# Falls abgeschaltet: alte Adresse wieder an
aws apigatewayv2 update-api --api-id $API_ID --no-disable-execute-api-endpoint

sed 's/UPSERT/DELETE/' alias.json > alias-weg.json
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID --change-batch file://alias-weg.json
aws apigatewayv2 delete-api-mapping --domain-name $DOMAIN --api-mapping-id $MAP_ID
aws apigatewayv2 delete-domain-name --domain-name $DOMAIN
# Nur wenn das Zertifikat sonst nirgends gebraucht wird:
aws acm delete-certificate --region $REGION --certificate-arn $CERT_ARN
rm alias.json alias-weg.json
```

## Mehr dazu
- [AWS: Regional Custom Domain](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-regional-api-custom-domain-create.html)
- [AWS: API Mappings](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-mappings.html)
- [Zertifikat in API Gateway tauschen](../acm/zertifikat-in-api-gateway-verwenden.md)
