[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlersuche: CloudFront meldet 403, 502 oder 504

**Dienst:** CloudFront · **Stichwörter:** cloudfront, 403, 502, 504, accessdenied, access denied, bad gateway, gateway timeout, the request could not be satisfied, error from cloudfront, oac, signed url, nons3origindnserror, fehlersuche

## Ziel
Finden, ob CloudFront oder der Origin den Fehler macht, und ihn beheben.

## Voraussetzungen
Leserechte auf CloudFront, S3 und den Load Balancer.

## Der Reihe nach prüfen
**1. Antwort ansehen**
```bash
DIST_ID=E1ABCDEFGHIJKL    # deine Distribution
DIST_DOMAIN=$(aws cloudfront get-distribution --id $DIST_ID \
  --query Distribution.DomainName --output text)
curl -s -D - https://$DIST_DOMAIN/index.html | head -30
```

| Was du siehst | Weiter bei |
|---|---|
| `403`, XML mit `AccessDenied` | 3 (S3) |
| `403` nur auf einem geschützten Pfad | Signatur fehlt: [Signed URLs](signed-urls-mit-key-group.md) |
| `403`, HTML «The request could not be satisfied» | 4 (CloudFront) |
| `502` | 5 |
| `504` | 6 |

**2. Origin und Status ablesen**
```bash
aws cloudfront get-distribution --id $DIST_ID \
  --query 'Distribution.[Status,DistributionConfig.Enabled,DistributionConfig.DefaultRootObject,DistributionConfig.Origins.Items[].[Id,DomainName,OriginAccessControlId,CustomOriginConfig.OriginProtocolPolicy]]'
```
Erwartet: `Deployed` und `true`. Bei `InProgress` zuerst warten.

**3. 403 von S3**
```bash
BUCKET=firma-reports    # Bucket aus Schritt 2
aws s3api head-object --bucket $BUCKET --key index.html
aws s3api get-bucket-policy --bucket $BUCKET --query Policy --output text | python3 -m json.tool
```
- `404` beim ersten Befehl → Datei fehlt oder heisst anders. Gross- und Kleinschreibung zählt.
- Policy fehlt oder `AWS:SourceArn` nennt eine andere Distribution → [Policy für OAC](../../Policy/s3/s3-bucket-policy-cloudfront-oac.md).
- `OriginAccessControlId` in Schritt 2 ist leer → OAC beim Origin wählen: [Distribution mit OAC](distribution-vor-privatem-s3-mit-oac.md).
- Nur `/` geht nicht → [Default root object](default-root-object-und-unterordner.md).
- Bucket mit eigenem KMS-Key → CloudFront fehlt in der Key Policy (steht in der OAC-Anleitung).

**4. 403 von CloudFront**
```bash
aws cloudfront get-distribution-config --id $DIST_ID \
  --query 'DistributionConfig.[Aliases.Items,Restrictions.GeoRestriction,WebACLId,DefaultCacheBehavior.AllowedMethods.Items]'
```
- Eigene Domain fehlt unter Aliases → [Eigene Domain](eigene-domain-mit-acm-zertifikat.md).
- Land gesperrt → [Länder sperren](laender-sperren.md).
- WebACLId gesetzt → im WAF die blockierende Regel suchen.
- POST oder PUT gibt 403 → Methode fehlt in AllowedMethods.

**5. 502: Verbindung zum Origin kommt nicht zustande**
```bash
ORIGIN=webshop-alb-123456789.eu-central-1.elb.amazonaws.com    # aus Schritt 2
dig +short $ORIGIN
curl -s -o /dev/null -w '%{http_code}\n' http://$ORIGIN/
openssl s_client -connect $ORIGIN:443 -servername $ORIGIN < /dev/null 2>/dev/null | openssl x509 -noout -subject -dates
```
- Kein DNS-Ergebnis → Origin-Name falsch.
- Zertifikat passt nicht zum Origin-Namen, ist abgelaufen oder selbst signiert → gültiges Zertifikat oder Protocol **HTTP only**.

**6. 504: Origin antwortet nicht**
```bash
nc -zv -w 5 $ORIGIN 80
aws elbv2 describe-load-balancers --region eu-central-1 \
  --query 'LoadBalancers[].[LoadBalancerName,Scheme,SecurityGroups[0]]' --output table
```
- Security Group lässt CloudFront nicht herein → Prefix List `com.amazonaws.global.cloudfront.origin-facing` erlauben: [Distribution vor ALB](distribution-vor-alb.md). Dann ist `nc` vom eigenen PC aus blockiert, das ist richtig so.
- Scheme `internal` → CloudFront erreicht ihn nicht über das Internet. VPC Origin nehmen oder ALB `internet-facing` neu bauen.
- Port offen, Antwort langsam → Targets prüfen: [Health Check](../elb/health-check-einstellen-und-fehler-finden.md). Notfalls Response timeout beim Origin erhöhen (Standard 30 Sekunden).

## Prüfen, ob es geht
Alte Fehler aus dem Cache nehmen, dann nochmals abrufen:
```bash
INV=$(aws cloudfront create-invalidation --distribution-id $DIST_ID --paths '/*' \
  --query Invalidation.Id --output text)
aws cloudfront wait invalidation-completed --distribution-id $DIST_ID --id $INV
curl -s -o /dev/null -w '%{http_code}\n' https://$DIST_DOMAIN/index.html
```
Erwartet: `200`.

## Typische Fehler
- Korrigiert, Fehler bleibt → Fehlerantworten liegen im Cache, normalerweise 10 Sekunden. Invalidation machen.
- Origin ist die `s3-website`-Adresse → damit geht keine OAC. Normalen Bucket-Namen nehmen.
- Fehler wird als `200` mit `index.html` angezeigt → Custom Error Response verdeckt ihn. Zum Suchen kurz entfernen.
- Host-Header an S3 weitergegeben → gibt 403. Bei S3 keine Origin request policy **AllViewer** setzen.

## Aufräumen
Nichts angelegt. Geänderte Einstellungen (z. B. entfernte Fehlerseite) wieder zurückstellen.

## Mehr dazu
- AWS: [403](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/http-403-permission-denied.html), [502](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/http-502-bad-gateway.html), [504](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/http-504-gateway-timeout.html)
- [Standard Logs nach S3](standard-logs-nach-s3.md)
