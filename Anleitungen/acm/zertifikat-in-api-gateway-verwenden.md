[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Zertifikat in API Gateway verwenden und tauschen

**Dienst:** ACM, API Gateway · **Stichwörter:** acm, api gateway, custom domain name, regional, edge-optimized, region, zertifikat tauschen, update-domain-name, create-domain-name, tls 1.2, AWSServiceRoleForAPIGateway

## Ziel
Ein ACM-Zertifikat an einen Custom Domain Name von API Gateway hängen und später gegen ein neues tauschen. Mapping, Route 53 und Aufruf stehen in [Eigene Domain mit Zertifikat](../api-gateway/eigene-domain-mit-zertifikat.md).

## Voraussetzungen
Zertifikat **Issued**, Name passt zur Domain, in der richtigen Region:

| Endpoint type | Region des Zertifikats |
|---|---|
| **Regional** (HTTP API immer) | gleiche Region wie die API |
| **Edge-optimized** (nur REST API) | `us-east-1` |

Noch keines da: [Zertifikat anfordern](zertifikat-anfordern-dns-validierung.md).

## Schritte in der Konsole
1. API Gateway → **Custom domain names** → **Create**.
2. **Domain name**: `api.example.com`.
3. **Routing mode**: **API mappings only**. **API endpoint type**: **Regional**.
4. ACM-Zertifikat wählen → **Create**.
5. Tauschen: Domain öffnen → Endpoint configuration bearbeiten → neues Zertifikat wählen → speichern.

## Schritte mit der CLI
```bash
REGION=eu-central-1
CERT_ARN=arn:aws:acm:eu-central-1:111122223333:certificate/11111111-2222-3333-4444-555555555555

# 1. Deckt das Zertifikat die Domain ab?
aws acm describe-certificate --region $REGION --certificate-arn $CERT_ARN \
  --query 'Certificate.[Status,SubjectAlternativeNames]'

# 2. Domain mit Zertifikat anlegen
aws apigatewayv2 create-domain-name --region $REGION \
  --domain-name api.example.com \
  --domain-name-configurations CertificateArn=$CERT_ARN,EndpointType=REGIONAL,SecurityPolicy=TLS_1_2
```

Später tauschen:
```bash
NEU_ARN=arn:aws:acm:eu-central-1:111122223333:certificate/66666666-7777-8888-9999-000000000000
aws apigatewayv2 update-domain-name --region $REGION \
  --domain-name api.example.com \
  --domain-name-configurations CertificateArn=$NEU_ARN,EndpointType=REGIONAL,SecurityPolicy=TLS_1_2
```

## Prüfen, ob es geht
```bash
aws apigatewayv2 get-domain-name --region $REGION --domain-name api.example.com \
  --query 'DomainNameConfigurations[0].[DomainNameStatus,CertificateArn]' --output text
# erwartet: AVAILABLE und die richtige ARN. Bei UPDATING warten

# Zertifikat ansehen, geht auch ohne DNS-Eintrag
ZIEL=$(aws apigatewayv2 get-domain-name --region $REGION --domain-name api.example.com \
  --query 'DomainNameConfigurations[0].ApiGatewayDomainName' --output text)
openssl s_client -connect $ZIEL:443 -servername api.example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -ext subjectAltName -enddate
```
Erwartet: `DNS:api.example.com` oder `DNS:*.example.com`.

## Typische Fehler
- Zertifikat fehlt in der Auswahl → falsche Region → Tabelle oben.
- Domain lässt sich nicht anlegen → Zertifikat deckt den Namen nicht ab oder ist nicht Issued.
- HTTP API lässt sich nicht zuordnen → Domain ist edge-optimized → als **Regional** anlegen.

## Aufräumen
```bash
aws apigatewayv2 delete-domain-name --region $REGION --domain-name api.example.com
aws acm delete-certificate --region $REGION --certificate-arn $CERT_ARN
# Falls getauscht:
aws acm delete-certificate --region $REGION --certificate-arn $NEU_ARN
```
Zuerst die Domain, dann die Zertifikate.

## Mehr dazu
- [AWS: Zertifikate für Custom Domains](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-specify-certificate-for-custom-domain-name.html)
- [AWS: Regional Custom Domain](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-regional-api-custom-domain-create.html)
- [Policy: Zertifikat anfordern](../../Policy/acm/acm-zertifikat.md)
