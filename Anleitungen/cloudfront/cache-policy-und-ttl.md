[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Cache Policy anlegen und TTL steuern

**Dienst:** CloudFront · **Stichwörter:** cloudfront, cache policy, ttl, min ttl, default ttl, max ttl, cache-control, max-age, x-cache, hit from cloudfront, miss, cache key, query string, cachingoptimized, cachingdisabled

## Ziel
Dateien bleiben 5 Minuten im Cache, höchstens 1 Stunde. Der Parameter `version` in der URL erzeugt eigene Cache-Einträge.

## Voraussetzungen
Eine Distribution, z. B. [vor privatem S3-Bucket](distribution-vor-privatem-s3-mit-oac.md), und `jq`.

Oft genügt eine fertige Policy:

| Policy | Wofür | ID |
|---|---|---|
| CachingOptimized | statische Dateien, 24 Stunden | `658327ea-f89d-4fab-a63d-7e88639e58f6` |
| CachingDisabled | dynamische Seiten, API | `4135ea2d-6df8-44a3-9df3-4b5a84be39ad` |

## Schritte in der Konsole
1. CloudFront → **Policies** → Tab **Cache** → **Create cache policy**.
2. Name `firma-5min`. Minimum TTL `0`, Default TTL `300`, Maximum TTL `3600`.
3. Query strings: **Include specified query strings** → `version`. Headers und Cookies: **None**.
4. **Create**.
5. Distribution → Tab **Behaviors** → Default (`*`) → **Edit**.
6. Cache policy `firma-5min` → **Save changes**.

## Schritte mit der CLI
```bash
# 1. Distribution wählen
aws cloudfront list-distributions \
  --query 'DistributionList.Items[].[Id,DomainName,Comment]' --output table
DIST_ID=E1ABCDEFGHIJKL    # ID aus der Tabelle
DIST_DOMAIN=$(aws cloudfront get-distribution --id $DIST_ID \
  --query Distribution.DomainName --output text)

# 2. Cache Policy anlegen
cat > cache-policy.json <<'EOF'
{
  "Name": "firma-5min",
  "MinTTL": 0, "DefaultTTL": 300, "MaxTTL": 3600,
  "ParametersInCacheKeyAndForwardedToOrigin": {
    "EnableAcceptEncodingGzip": true,
    "EnableAcceptEncodingBrotli": true,
    "HeadersConfig": { "HeaderBehavior": "none" },
    "CookiesConfig": { "CookieBehavior": "none" },
    "QueryStringsConfig": {
      "QueryStringBehavior": "whitelist",
      "QueryStrings": { "Quantity": 1, "Items": ["version"] }
    }
  }
}
EOF
CP_ID=$(aws cloudfront create-cache-policy --cache-policy-config file://cache-policy.json \
  --query CachePolicy.Id --output text)

# 3. Konfiguration holen, Policy eintragen, speichern
ETAG=$(aws cloudfront get-distribution-config --id $DIST_ID --query ETag --output text)
aws cloudfront get-distribution-config --id $DIST_ID --query DistributionConfig > vorher.json
jq --arg cp "$CP_ID" '.DefaultCacheBehavior.CachePolicyId = $cp
  | .DefaultCacheBehavior |= del(.MinTTL, .DefaultTTL, .MaxTTL, .ForwardedValues)' vorher.json > neu.json
aws cloudfront update-distribution --id $DIST_ID --if-match $ETAG \
  --distribution-config file://neu.json --query Distribution.Status
aws cloudfront wait distribution-deployed --id $DIST_ID
```

Einzelne Datei anders cachen: beim Hochladen `Cache-Control` mitgeben. Der Wert gilt innerhalb von Minimum und Maximum TTL.
```bash
aws s3 cp logo.png s3://firma-reports/logo.png --cache-control "max-age=3600"
```

## Prüfen, ob es geht
```bash
curl -sI https://$DIST_DOMAIN/index.html | grep -iE 'x-cache|age'
curl -sI https://$DIST_DOMAIN/index.html | grep -iE 'x-cache|age'
```
Erwartet: zuerst `Miss from cloudfront`, beim zweiten Mal `Hit from cloudfront`. Mit `?version=2` am Ende wieder `Miss`.

## Typische Fehler
- Alte Datei bleibt, obwohl die TTL gesenkt wurde → schon gespeicherte Dateien behalten ihre alte Dauer. [Invalidation](invalidation.md) machen.
- Immer `Miss` → der Origin schickt `Cache-Control: no-cache`, oder zu viele Header oder Cookies sind im Cache Key.
- Benutzer sehen Daten von anderen → dynamische Seiten werden gecacht. CachingDisabled nehmen.
- Parameter kommt beim Origin nicht an → er fehlt in der Cache Policy. Dort eintragen oder eine Origin Request Policy setzen.

## Aufräumen
```bash
ETAG=$(aws cloudfront get-distribution-config --id $DIST_ID --query ETag --output text)
aws cloudfront update-distribution --id $DIST_ID --if-match $ETAG \
  --distribution-config file://vorher.json --query Distribution.Status
aws cloudfront wait distribution-deployed --id $DIST_ID
CP_ETAG=$(aws cloudfront get-cache-policy --id $CP_ID --query ETag --output text)
aws cloudfront delete-cache-policy --id $CP_ID --if-match $CP_ETAG
```
Eine benutzte Policy lässt sich nicht löschen. Darum zuerst die Distribution zurückstellen.

## Mehr dazu
- AWS: [Cache Policys anlegen](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cache-key-create-cache-policy.html)
- AWS: [Fertige Cache Policys](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-cache-policies.html)
- AWS: [Dauer im Cache](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Expiration.html)
