[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Eigene Fehlerseiten in CloudFront

**Dienst:** CloudFront · **Stichwörter:** cloudfront, fehlerseite, error page, custom error response, 404, 403, 503, accessdenied, error caching minimum ttl, single page app, index.html, customerrorresponses

## Ziel
Fehlt eine Datei, zeigt CloudFront `/fehler/404.html` mit Status 404 statt der XML-Meldung von S3.

## Voraussetzungen
- [Distribution vor privatem S3-Bucket mit OAC](distribution-vor-privatem-s3-mit-oac.md), Bucket `firma-reports`.
- `jq` (in der CloudShell vorhanden).

## Schritte in der Konsole
1. S3 → `firma-reports` → Datei `404.html` in den Ordner `fehler/` legen → **Upload**.
2. CloudFront → Distribution → Tab **Error pages** → **Create custom error response**.
3. HTTP error code **403**. Ein privater Bucket meldet fehlende Dateien als 403, nicht als 404.
4. Error caching minimum TTL `10`.
5. Customize error response **Yes** → Response page path `/fehler/404.html` → HTTP response code **404** → **Create**.
6. Schritte 2 bis 5 für den Code **404** wiederholen.

## Schritte mit der CLI
```bash
# 1. Distribution wählen
aws cloudfront list-distributions \
  --query 'DistributionList.Items[].[Id,DomainName,Comment]' --output table
DIST_ID=E1ABCDEFGHIJKL    # ID aus der Tabelle
DIST_DOMAIN=$(aws cloudfront get-distribution --id $DIST_ID \
  --query Distribution.DomainName --output text)

# 2. Fehlerseite hochladen
BUCKET=firma-reports
echo '<!DOCTYPE html><html lang="de"><meta charset="utf-8"><title>Nicht gefunden</title><h1>Seite nicht gefunden</h1></html>' > 404.html
aws s3 cp 404.html s3://$BUCKET/fehler/404.html --content-type text/html

# 3. Konfiguration holen (vorher.json ist auch das Backup)
ETAG=$(aws cloudfront get-distribution-config --id $DIST_ID --query ETag --output text)
aws cloudfront get-distribution-config --id $DIST_ID --query DistributionConfig > vorher.json

# 4. Fehlerseiten eintragen und speichern
jq '.CustomErrorResponses = { "Quantity": 2, "Items": [
  { "ErrorCode": 403, "ResponsePagePath": "/fehler/404.html", "ResponseCode": "404", "ErrorCachingMinTTL": 10 },
  { "ErrorCode": 404, "ResponsePagePath": "/fehler/404.html", "ResponseCode": "404", "ErrorCachingMinTTL": 10 }
] }' vorher.json > neu.json
aws cloudfront update-distribution --id $DIST_ID --if-match $ETAG \
  --distribution-config file://neu.json --query Distribution.Status
aws cloudfront wait distribution-deployed --id $DIST_ID
```
Das ersetzt alle bisherigen Fehlerseiten der Distribution.

**Single Page App** (React, Vue): `ResponsePagePath` auf `/index.html` und `ResponseCode` auf `"200"` setzen.

## Prüfen, ob es geht
```bash
curl -s -w '\n%{http_code}\n' https://$DIST_DOMAIN/gibt-es-nicht.html
```
Erwartet: der Text «Seite nicht gefunden» und `404`.

## Typische Fehler
- Immer noch XML mit `AccessDenied` → nur 404 eingetragen, S3 liefert aber 403. Beide eintragen.
- Fehlerseite selbst fehlt → Pfad beginnt nicht mit `/`, oder die Datei liegt nicht im Ordner `fehler/`.
- Datei ist jetzt da, Fehler bleibt → Fehler wird für die Error caching TTL gespeichert. Kurz warten oder [Invalidation](invalidation.md).
- Bei Ausfall des Servers (5xx) kommt keine Fehlerseite → sie liegt auf demselben Server. In einen S3-Bucket legen und per Behavior `/fehler/*` dorthin leiten: [Zwei Origins](zwei-origins-mit-behaviors.md).

## Aufräumen
```bash
ETAG=$(aws cloudfront get-distribution-config --id $DIST_ID --query ETag --output text)
aws cloudfront update-distribution --id $DIST_ID --if-match $ETAG \
  --distribution-config file://vorher.json --query Distribution.Status
aws cloudfront wait distribution-deployed --id $DIST_ID
aws s3 rm s3://$BUCKET/fehler/404.html
```

## Mehr dazu
- AWS: [Fehlerseiten einrichten](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/custom-error-pages-procedure.html)
- AWS: [Welche Codes gehen](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/creating-custom-error-pages.html)
- [Statische Webseite mit Fehlerseite](../ablaeufe/statische-webseite-s3-mit-fehlerseite.md)
