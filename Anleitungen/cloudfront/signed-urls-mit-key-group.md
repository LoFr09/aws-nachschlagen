[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Signed URLs mit Key Group

**Dienst:** CloudFront · **Stichwörter:** cloudfront, signed url, signierte url, key group, public key, trusted key group, ablaufzeit, privater download, accessdenied, key-pair-id, aws cloudfront sign, openssl

## Ziel
Dateien unter `/privat/` sind nur mit einer signierten URL abrufbar. Die URL läuft nach einer Stunde ab. Der Rest der Webseite bleibt offen.

Nur S3 ohne CloudFront: [Presigned URL](../s3/presigned-url.md) ist einfacher.

## Voraussetzungen
- [Distribution vor privatem S3-Bucket mit OAC](distribution-vor-privatem-s3-mit-oac.md), Bucket `firma-reports`.
- `openssl` und `jq` (beide in der CloudShell vorhanden).

## Schritte in der Konsole
1. Schlüsselpaar im Terminal erzeugen (CLI, Schritt 2).
2. CloudFront → **Public keys** → **Create public key** → Name `firma-key`, Inhalt von `public_key.pem` einfügen → **Create public key**. Die ID notieren.
3. **Key groups** → **Create key group** → Name `firma-keys`, `firma-key` wählen → **Create key group**.
4. Distribution → **Behaviors** → **Create behavior** → Path pattern `/privat/*`, Origin: der S3-Bucket.
5. Restrict viewer access **Yes** → **Trusted key groups** → `firma-keys` → **Create behavior**.
6. Warten, bis die Distribution ausgerollt ist. URL mit CLI, Schritt 6 erzeugen.

## Schritte mit der CLI
```bash
# 1. Distribution wählen
aws cloudfront list-distributions \
  --query 'DistributionList.Items[].[Id,DomainName,Comment]' --output table
DIST_ID=E1ABCDEFGHIJKL    # ID aus der Tabelle
DIST_DOMAIN=$(aws cloudfront get-distribution --id $DIST_ID \
  --query Distribution.DomainName --output text)
BUCKET=firma-reports

# 2. Schlüsselpaar: RSA 2048. Der private Key bleibt geheim.
openssl genrsa -out private_key.pem 2048
chmod 600 private_key.pem
openssl rsa -pubout -in private_key.pem -out public_key.pem

# 3. Public Key hochladen, Key Group anlegen
jq -n --arg k "$(cat public_key.pem)" --arg r "key-$(date +%s)" \
  '{ CallerReference: $r, Name: "firma-key", EncodedKey: ($k + "\n") }' > key.json
KEY_ID=$(aws cloudfront create-public-key --public-key-config file://key.json \
  --query PublicKey.Id --output text)
KG_ID=$(aws cloudfront create-key-group \
  --key-group-config "Name=firma-keys,Items=$KEY_ID" --query KeyGroup.Id --output text)

# 4. Behavior /privat/* anlegen: Kopie des Default Behaviors plus Key Group
ETAG=$(aws cloudfront get-distribution-config --id $DIST_ID --query ETag --output text)
aws cloudfront get-distribution-config --id $DIST_ID --query DistributionConfig > vorher.json
jq --arg kg "$KG_ID" '
  .CacheBehaviors.Items = [ .DefaultCacheBehavior + {
      "PathPattern": "/privat/*",
      "TrustedKeyGroups": { "Enabled": true, "Quantity": 1, "Items": [$kg] }
    } ] + (.CacheBehaviors.Items // [])
  | .CacheBehaviors.Quantity = (.CacheBehaviors.Items | length)' vorher.json > neu.json
aws cloudfront update-distribution --id $DIST_ID --if-match $ETAG \
  --distribution-config file://neu.json --query Distribution.Status
aws cloudfront wait distribution-deployed --id $DIST_ID

# 5. Testdatei
echo "geheim" > bericht.txt
aws s3 cp bericht.txt s3://$BUCKET/privat/bericht.txt

# 6. URL signieren, 1 Stunde gültig
URL=$(aws cloudfront sign --url https://$DIST_DOMAIN/privat/bericht.txt \
  --key-pair-id $KEY_ID --private-key file://private_key.pem \
  --date-less-than $(date -u -d '+1 hour' +%Y-%m-%dT%H:%M:%S))
echo "$URL"
```

## Prüfen, ob es geht
```bash
curl -s -o /dev/null -w '%{http_code}\n' https://$DIST_DOMAIN/privat/bericht.txt
curl -s "$URL"
```
Erwartet: zuerst `403`, mit der signierten URL der Text `geheim`.

## Typische Fehler
- Ohne Signatur kommt `200` mit der Startseite statt `403` → eine Custom Error Response für 403 verdeckt die Sperre. Tab **Error pages** → löschen.
- `403` mit signierter URL → abgelaufen, falsche `Key-Pair-Id` (die ID des Public Keys, nicht der Key Group) oder falscher privater Key.
- Auf der Kommandozeile abgeschnitten → URL in Anführungszeichen setzen, sie enthält `&`.
- Datei ist ohne Signatur abrufbar → ein Behavior weiter oben passt zuerst. `/privat/*` nach oben schieben.
- Eigene Domain → die URL mit genau der Domain signieren, die der Benutzer aufruft.

## Aufräumen
```bash
ETAG=$(aws cloudfront get-distribution-config --id $DIST_ID --query ETag --output text)
aws cloudfront update-distribution --id $DIST_ID --if-match $ETAG \
  --distribution-config file://vorher.json --query Distribution.Status
aws cloudfront wait distribution-deployed --id $DIST_ID
KG_ETAG=$(aws cloudfront get-key-group --id $KG_ID --query ETag --output text)
aws cloudfront delete-key-group --id $KG_ID --if-match $KG_ETAG
KEY_ETAG=$(aws cloudfront get-public-key --id $KEY_ID --query ETag --output text)
aws cloudfront delete-public-key --id $KEY_ID --if-match $KEY_ETAG
aws s3 rm s3://$BUCKET/privat/bericht.txt
rm -f private_key.pem public_key.pem
```
Reihenfolge: Distribution, Key Group, Public Key.

## Mehr dazu
- AWS: [Signer und Key Groups](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-trusted-signers.html)
- AWS: [Signed URLs](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-signed-urls.html)
- [403 und 504 finden](fehlersuche-403-und-504.md)
