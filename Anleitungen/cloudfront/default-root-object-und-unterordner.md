[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Startseite und index.html in Unterordnern

**Dienst:** CloudFront · **Stichwörter:** cloudfront, default root object, index.html, unterordner, subdirectory, accessdenied, 403 auf startseite, ordner, url rewrite, cloudfront function, invaliddefaultrootobject

## Ziel
- `https://dxxxx.cloudfront.net/` zeigt `index.html`.
- `/hilfe/` und `/hilfe` zeigen `hilfe/index.html`.

Das Default root object gilt nur für `/`. Für Unterordner braucht es eine kleine CloudFront Function.

## Voraussetzungen
- [Distribution vor privatem S3-Bucket](distribution-vor-privatem-s3-mit-oac.md) mit `index.html` und `hilfe/index.html`.
- `jq` (in der CloudShell vorhanden).

## Schritte in der Konsole
1. CloudFront → Distribution → Tab **General** → Settings **Edit**.
2. Default root object `index.html` (ohne `/` davor) → **Save changes**.
3. **Functions** → **Create function** → Name `ordner-index`, Runtime **cloudfront-js-2.0** → **Create function**.
4. Code aus `ordner-index.js` (unten) einfügen → **Save changes**.
5. Tab **Publish** → **Publish function**.
6. **Add association** → Distribution, **Viewer request**, **Default (\*)** → **Add association**.

## Schritte mit der CLI
```bash
# 1. Distribution wählen
aws cloudfront list-distributions \
  --query 'DistributionList.Items[].[Id,DomainName,Comment]' --output table
DIST_ID=E1ABCDEFGHIJKL    # ID aus der Tabelle
DIST_DOMAIN=$(aws cloudfront get-distribution --id $DIST_ID \
  --query Distribution.DomainName --output text)

# 2. Function: hängt index.html an
cat > ordner-index.js <<'EOF'
function handler(event) {
  var request = event.request;
  var uri = request.uri;
  if (uri.endsWith('/')) {
    request.uri = uri + 'index.html';
  } else if (!uri.split('/').pop().includes('.')) {
    request.uri = uri + '/index.html';
  }
  return request;
}
EOF
F_ETAG=$(aws cloudfront create-function --name ordner-index \
  --function-config '{"Comment":"index.html in Unterordnern","Runtime":"cloudfront-js-2.0"}' \
  --function-code fileb://ordner-index.js --query ETag --output text)
F_ARN=$(aws cloudfront publish-function --name ordner-index --if-match $F_ETAG \
  --query FunctionSummary.FunctionMetadata.FunctionARN --output text)

# 3. Beides in der Distribution eintragen
ETAG=$(aws cloudfront get-distribution-config --id $DIST_ID --query ETag --output text)
aws cloudfront get-distribution-config --id $DIST_ID --query DistributionConfig > vorher.json
jq --arg f "$F_ARN" '.DefaultRootObject = "index.html"
  | .DefaultCacheBehavior.FunctionAssociations =
    { "Quantity": 1, "Items": [ { "FunctionARN": $f, "EventType": "viewer-request" } ] }' vorher.json > neu.json
aws cloudfront update-distribution --id $DIST_ID --if-match $ETAG \
  --distribution-config file://neu.json --query Distribution.Status
aws cloudfront wait distribution-deployed --id $DIST_ID
```

## Prüfen, ob es geht
```bash
for P in / /hilfe/ /hilfe /hilfe/index.html; do
  echo "$P $(curl -s -o /dev/null -w '%{http_code}' https://$DIST_DOMAIN$P)"
done
```
Erwartet: viermal `200`. Im Browser zeigt `/hilfe/` die Hilfe. Kommt dort die Startseite, verdeckt eine Custom Error Response (403 → `/index.html`) den Fehler.

## Typische Fehler
- `403 AccessDenied` auf `/` → Default root object fehlt, beginnt mit `/`, oder die Datei heisst anders (`Index.html`).
- `403` nur in Unterordnern → Function nicht veröffentlicht oder nicht verbunden.
- Bilder und CSS fehlen bei `/hilfe` → relative Pfade in der Seite. Im HTML mit `/` beginnen, z. B. `/css/stil.css`.
- Dateien ohne Endung sind nicht mehr abrufbar → die Function hält sie für Ordner. Ausnahme im Code ergänzen.
- Fehler bleibt nach der Korrektur → Antwort ist noch im Cache. [Invalidation](invalidation.md) auf `/*`.

## Aufräumen
```bash
ETAG=$(aws cloudfront get-distribution-config --id $DIST_ID --query ETag --output text)
aws cloudfront update-distribution --id $DIST_ID --if-match $ETAG \
  --distribution-config file://vorher.json --query Distribution.Status
aws cloudfront wait distribution-deployed --id $DIST_ID
F_ETAG=$(aws cloudfront describe-function --name ordner-index --query ETag --output text)
aws cloudfront delete-function --name ordner-index --if-match $F_ETAG
```

## Mehr dazu
- AWS: [Default root object](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DefaultRootObject.html)
- AWS: [Function mit einem Behavior verbinden](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/associate-function.html)
- [URLs umleiten](cloudfront-function-umleitung.md)
