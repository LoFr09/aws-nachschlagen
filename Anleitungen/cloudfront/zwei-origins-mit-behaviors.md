[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Zwei Origins: Webseite aus S3, /api/* vom Load Balancer

**Dienst:** CloudFront · **Stichwörter:** cloudfront, zwei origins, behavior, cache behavior, path pattern, /api/*, s3 und alb, mehrere ziele, reihenfolge, precedence, pfad, routing

## Ziel
Eine Domain, zwei Ziele: `/api/*` geht zum ALB, alles andere kommt aus dem S3-Bucket.

## Voraussetzungen
- [Distribution vor privatem S3-Bucket](distribution-vor-privatem-s3-mit-oac.md). Sie ist der Default.
- ALB `webshop-alb` (internet-facing, Port 80), dessen Anwendung unter `/api/…` antwortet: [ALB anlegen](../elb/alb-mit-target-group-anlegen.md). Er kostet laufend.
- `jq` (in der CloudShell vorhanden).

## Schritte in der Konsole
1. CloudFront → Distribution → Tab **Origins** → **Create origin**.
2. Origin domain: `webshop-alb` wählen. Protocol **HTTP only** → **Create origin**.
3. Tab **Behaviors** → **Create behavior**.
4. Path pattern `/api/*`, Origin: der ALB.
5. Viewer protocol policy **Redirect HTTP to HTTPS**, Allowed HTTP methods mit **POST**.
6. Cache policy **CachingDisabled**, Origin request policy **AllViewer** → **Create behavior**.
7. In der Liste muss `/api/*` über Default (`*`) stehen. Der erste Treffer gewinnt.

## Schritte mit der CLI
```bash
# 1. Distribution wählen
aws cloudfront list-distributions \
  --query 'DistributionList.Items[].[Id,DomainName,Comment]' --output table
DIST_ID=E1ABCDEFGHIJKL    # ID aus der Tabelle
DIST_DOMAIN=$(aws cloudfront get-distribution --id $DIST_ID \
  --query Distribution.DomainName --output text)
ALB_DNS=$(aws elbv2 describe-load-balancers --names webshop-alb --region eu-central-1 \
  --query 'LoadBalancers[0].DNSName' --output text)

# 2. Konfiguration holen
ETAG=$(aws cloudfront get-distribution-config --id $DIST_ID --query ETag --output text)
aws cloudfront get-distribution-config --id $DIST_ID --query DistributionConfig > vorher.json

# 3. Origin und Behavior dazu. Das Behavior ist eine Kopie des Defaults, damit kein Pflichtfeld fehlt
jq --arg alb "$ALB_DNS" '
  .Origins.Items += [ {
    "Id": "alb-api", "DomainName": $alb, "OriginPath": "",
    "CustomHeaders": { "Quantity": 0 },
    "ConnectionAttempts": 3, "ConnectionTimeout": 10,
    "CustomOriginConfig": {
      "HTTPPort": 80, "HTTPSPort": 443, "OriginProtocolPolicy": "http-only",
      "OriginSslProtocols": { "Quantity": 1, "Items": ["TLSv1.2"] },
      "OriginReadTimeout": 30, "OriginKeepaliveTimeout": 5 }
  } ]
  | .Origins.Quantity = (.Origins.Items | length)
  | .CacheBehaviors.Items = [ .DefaultCacheBehavior + {
      "PathPattern": "/api/*",
      "TargetOriginId": "alb-api",
      "ViewerProtocolPolicy": "redirect-to-https",
      "CachePolicyId": "4135ea2d-6df8-44a3-9df3-4b5a84be39ad",
      "OriginRequestPolicyId": "216adef6-5c7f-47e4-b989-5492eafa07d3",
      "FunctionAssociations": { "Quantity": 0 },
      "AllowedMethods": {
        "Quantity": 7, "Items": ["GET", "HEAD", "OPTIONS", "PUT", "POST", "PATCH", "DELETE"],
        "CachedMethods": { "Quantity": 2, "Items": ["GET", "HEAD"] } }
    } ] + (.CacheBehaviors.Items // [])
  | .CacheBehaviors.Quantity = (.CacheBehaviors.Items | length)
' vorher.json > neu.json

# 4. Speichern
aws cloudfront update-distribution --id $DIST_ID --if-match $ETAG \
  --distribution-config file://neu.json --query Distribution.Status
aws cloudfront wait distribution-deployed --id $DIST_ID
```

## Prüfen, ob es geht
```bash
curl -s -o /dev/null -w '%{http_code}\n' https://$DIST_DOMAIN/index.html
curl -s -w '\n%{http_code}\n' https://$DIST_DOMAIN/api/status    # Pfad deiner Anwendung
```
Erwartet: `200` mit der Datei aus S3 und die Antwort deiner Anwendung.

## Typische Fehler
- `404` von der Anwendung → CloudFront schickt den ganzen Pfad mit `/api/` weiter. Die Anwendung muss `/api/…` kennen.
- Statt der API kommt `index.html` → eine Custom Error Response für 403 oder 404 gilt für die ganze Distribution, auch für die API.
- `/api` ohne Schrägstrich geht nach S3 → das Muster `/api/*` passt nicht darauf. Zweites Behavior `/api` anlegen.
- `504` bei `/api/*` → Security Group des ALB lässt CloudFront nicht herein: [Distribution vor ALB](distribution-vor-alb.md).
- POST gibt `403` → Allowed methods enthält kein POST.

## Aufräumen
```bash
ETAG=$(aws cloudfront get-distribution-config --id $DIST_ID --query ETag --output text)
aws cloudfront update-distribution --id $DIST_ID --if-match $ETAG \
  --distribution-config file://vorher.json --query Distribution.Status
aws cloudfront wait distribution-deployed --id $DIST_ID
```
`vorher.json` enthält den zweiten Origin nicht, er ist damit auch weg. Danach den ALB löschen, falls er nur für die Übung war.

## Mehr dazu
- AWS: [Cache Behavior, Path pattern](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html)
- AWS: [Origin-Einstellungen](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesOrigin.html)
- [Cache Policy und TTL](cache-policy-und-ttl.md)
