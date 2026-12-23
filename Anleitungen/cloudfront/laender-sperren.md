[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Länder sperren oder erlauben (Geographic Restrictions)

**Dienst:** CloudFront · **Stichwörter:** cloudfront, geo restriction, geoblocking, geographic restrictions, land sperren, whitelist, blacklist, allow list, block list, 403, country, schweiz, ch

## Ziel
Nur Besucher aus der Schweiz und Liechtenstein kommen auf die Seite. Alle anderen erhalten `403`.

## Voraussetzungen
Eine Distribution, z. B. [vor privatem S3-Bucket](distribution-vor-privatem-s3-mit-oac.md), und `jq`.

Die Sperre gilt immer für die ganze Distribution, nicht für einzelne Pfade.

## Schritte in der Konsole
1. CloudFront → Distribution → Tab **Security** → **Geographic restrictions** → **Edit**.
2. **Allow list** wählen (nur diese Länder) oder **Block list** (alle ausser diesen).
3. **Switzerland** und **Liechtenstein** hinzufügen → **Save changes**.
4. Warten, bis die Distribution ausgerollt ist.

## Schritte mit der CLI
```bash
# 1. Distribution wählen
aws cloudfront list-distributions \
  --query 'DistributionList.Items[].[Id,DomainName,Comment]' --output table
DIST_ID=E1ABCDEFGHIJKL    # ID aus der Tabelle
DIST_DOMAIN=$(aws cloudfront get-distribution --id $DIST_ID \
  --query Distribution.DomainName --output text)

# 2. Konfiguration holen, Länder eintragen, speichern
ETAG=$(aws cloudfront get-distribution-config --id $DIST_ID --query ETag --output text)
aws cloudfront get-distribution-config --id $DIST_ID --query DistributionConfig > vorher.json
jq '.Restrictions = { "GeoRestriction": {
  "RestrictionType": "whitelist", "Quantity": 2, "Items": ["CH", "LI"] } }' vorher.json > neu.json
aws cloudfront update-distribution --id $DIST_ID --if-match $ETAG \
  --distribution-config file://neu.json --query Distribution.Status
aws cloudfront wait distribution-deployed --id $DIST_ID
```
Länder sperren statt erlauben: `"RestrictionType": "blacklist"`. Ländercodes: zwei Buchstaben, ISO 3166-1.

## Prüfen, ob es geht
```bash
aws cloudfront get-distribution-config --id $DIST_ID \
  --query DistributionConfig.Restrictions.GeoRestriction
curl -s -o /dev/null -w '%{http_code}\n' https://$DIST_DOMAIN/
```
Erwartet: `whitelist` mit `CH` und `LI`. Vom PC in der Schweiz `200`, in der CloudShell in `us-east-1` `403`.

## Typische Fehler
- Du sperrst dich selbst aus → VPN oder CloudShell liegt in einem anderen Land.
- Einzelne Besucher aus einem gesperrten Land kommen durch → kennt CloudFront das Land einer IP nicht, liefert es die Seite aus.
- Direkter Zugriff auf den Server geht weiter → die Sperre gilt nur über CloudFront. Origin absichern: [Distribution vor ALB](distribution-vor-alb.md).
- Statt `403` erscheint die eigene Startseite → eine Custom Error Response für 403 ist gesetzt. Eigene Seite dafür: [Fehlerseiten](eigene-fehlerseiten.md).

## Aufräumen
```bash
ETAG=$(aws cloudfront get-distribution-config --id $DIST_ID --query ETag --output text)
aws cloudfront update-distribution --id $DIST_ID --if-match $ETAG \
  --distribution-config file://vorher.json --query Distribution.Status
aws cloudfront wait distribution-deployed --id $DIST_ID
```

## Mehr dazu
- AWS: [Inhalte nach Land einschränken](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/georestrictions.html)
- [Geolocation Routing](../route53/geolocation-routing.md) (anderer Inhalt pro Land, keine Sperre)
