[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# CloudFront Function: URLs umleiten

**Dienst:** CloudFront · **Stichwörter:** cloudfront, cloudfront functions, function, redirect, umleitung, 301, 302, www, viewer request, javascript, cloudfront-js-2.0, publish, functionassociations, functioninuse

## Ziel
`/alt` leitet auf `/neu.html` um, `/blog/…` auf `/news/…`. Die Umleitung passiert direkt in CloudFront, ohne Server.

## Voraussetzungen
Eine Distribution, z. B. [vor privatem S3-Bucket](distribution-vor-privatem-s3-mit-oac.md), und `jq`.

## Schritte in der Konsole
1. CloudFront → **Functions** → **Create function** → Name `umleitung`, Runtime **cloudfront-js-2.0** → **Create function**.
2. Code aus `umleitung.js` (unten) einfügen → **Save changes**.
3. Tab **Test** → Event type **Viewer request**, URL path `/alt` → **Test function**. Erwartet: Status `301`.
4. Tab **Publish** → **Publish function**.
5. **Add association** → Distribution wählen, Event type **Viewer request**, Cache behavior **Default (\*)** → **Add association**.
6. Warten, bis die Distribution ausgerollt ist.

## Schritte mit der CLI
```bash
# 1. Distribution wählen
aws cloudfront list-distributions \
  --query 'DistributionList.Items[].[Id,DomainName,Comment]' --output table
DIST_ID=E1ABCDEFGHIJKL    # ID aus der Tabelle
DIST_DOMAIN=$(aws cloudfront get-distribution --id $DIST_ID \
  --query Distribution.DomainName --output text)

# 2. Code
cat > umleitung.js <<'EOF'
function handler(event) {
  var request = event.request;
  var uri = request.uri;
  var ziele = { '/alt': '/neu.html', '/kontakt': '/ueber-uns.html' };
  var ziel = ziele[uri];

  if (!ziel && uri.startsWith('/blog/')) {
    ziel = uri.replace('/blog/', '/news/');
  }
  if (ziel) {
    return {
      statusCode: 301,
      statusDescription: 'Moved Permanently',
      headers: { location: { value: ziel } }
    };
  }
  return request;
}
EOF

# 3. Function anlegen
F_ETAG=$(aws cloudfront create-function --name umleitung \
  --function-config '{"Comment":"Umleitungen","Runtime":"cloudfront-js-2.0"}' \
  --function-code fileb://umleitung.js --query ETag --output text)

# 4. Testen
cat > event.json <<'EOF'
{ "version": "1.0", "context": { "eventType": "viewer-request" },
  "viewer": { "ip": "198.51.100.11" },
  "request": { "method": "GET", "uri": "/alt", "querystring": {}, "headers": {}, "cookies": {} } }
EOF
aws cloudfront test-function --name umleitung --if-match $F_ETAG \
  --event-object fileb://event.json \
  --query 'TestResult.[FunctionOutput,FunctionErrorMessage]'

# 5. Veröffentlichen
F_ARN=$(aws cloudfront publish-function --name umleitung --if-match $F_ETAG \
  --query FunctionSummary.FunctionMetadata.FunctionARN --output text)

# 6. Mit der Distribution verbinden
ETAG=$(aws cloudfront get-distribution-config --id $DIST_ID --query ETag --output text)
aws cloudfront get-distribution-config --id $DIST_ID --query DistributionConfig > vorher.json
jq --arg f "$F_ARN" '.DefaultCacheBehavior.FunctionAssociations =
  { "Quantity": 1, "Items": [ { "FunctionARN": $f, "EventType": "viewer-request" } ] }' vorher.json > neu.json
aws cloudfront update-distribution --id $DIST_ID --if-match $ETAG \
  --distribution-config file://neu.json --query Distribution.Status
aws cloudfront wait distribution-deployed --id $DIST_ID
```

Code später ändern: `aws cloudfront update-function` (gleiche Optionen wie beim Anlegen, dazu `--if-match`), danach wieder Schritt 5.

## Prüfen, ob es geht
```bash
curl -sI https://$DIST_DOMAIN/alt | grep -iE 'HTTP|location|x-cache'
```
Erwartet: `301`, `location: /neu.html`, `x-cache: FunctionGeneratedResponse from cloudfront`.

## Typische Fehler
- Function lässt sich nicht verbinden → sie ist noch nicht veröffentlicht (**Publish**).
- Änderung wirkt nicht → nach dem Speichern nochmals veröffentlichen.
- Endlose Umleitung → das Ziel passt selbst wieder auf eine Regel.
- Browser leitet immer noch um, obwohl die Regel weg ist → 301 bleibt im Browser gespeichert. Zum Testen `302` und `curl` benutzen.
- Zweite Function geht nicht dazu → pro Behavior und Event nur eine. Code zusammenlegen.

## Aufräumen
Zuerst die Verbindung lösen, dann die Function löschen:
```bash
ETAG=$(aws cloudfront get-distribution-config --id $DIST_ID --query ETag --output text)
aws cloudfront update-distribution --id $DIST_ID --if-match $ETAG \
  --distribution-config file://vorher.json --query Distribution.Status
aws cloudfront wait distribution-deployed --id $DIST_ID
F_ETAG=$(aws cloudfront describe-function --name umleitung --query ETag --output text)
aws cloudfront delete-function --name umleitung --if-match $F_ETAG
```

## Mehr dazu
- AWS: [Einfache Function anlegen](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/functions-tutorial.html)
- AWS: [Aufbau des Events](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/functions-event-structure.html)
- [Unterordner mit index.html](default-root-object-und-unterordner.md)
