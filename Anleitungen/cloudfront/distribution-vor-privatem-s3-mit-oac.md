[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Distribution vor privatem S3-Bucket mit OAC

**Dienst:** CloudFront · **Stichwörter:** cloudfront, distribution, cdn, oac, origin access control, s3 origin, privat, bucket policy, aws:sourcearn, default root object, index.html, cache policy, redirect-to-https, custom error response

## Ziel
Der Bucket bleibt privat (Block Public Access an). Inhalte sind nur über die CloudFront-Adresse `https://dxxxx.cloudfront.net` erreichbar, `/` liefert `index.html`.

## Voraussetzungen
- Privater Bucket `firma-reports` mit `index.html`, siehe [../s3/bucket-privat-versioning-verschluesselung.md](../s3/bucket-privat-versioning-verschluesselung.md).
- **Kein** Static Website Hosting als Origin: Ein Website-Endpunkt (`s3-website`) geht nicht mit OAC. Origin ist der normale Bucket.
- Object Ownership des Buckets auf «Bucket owner enforced» (Standard bei neuen Buckets).

## Schritte in der Konsole
Ablauf laut CloudFront-Doku (Getting started, Stand Dezember 2026):
1. CloudFront → Create distribution.
2. Distribution name eintragen → Single website or app → Next.
3. Origin type: Amazon S3. S3 origin: Browse S3 → Bucket `firma-reports` wählen (nicht die `s3-website`-Adresse).
4. Settings: Use recommended origin settings. Damit richtet CloudFront die OAC selbst ein.
5. Enable security protections: WAF nur, wenn verlangt (kostet). Next.
6. Create distribution. CloudFront passt die Bucket Policy dabei selbst an. Danach unter S3 → Permissions → Bucket Policy kontrollieren, dass sie `cloudfront.amazonaws.com` und `AWS:SourceArn` mit deiner Distribution enthält.
7. Default root object: Distribution → Tab General → Settings → Edit → Default root object `index.html` (ohne `/`). Save changes.
8. Optional, wenn verlangt: eine Custom error response anlegen, z. B. HTTP 403 → Response page path `/index.html`, HTTP response code 200.
9. Warten, bis im Details-Bereich Last modified statt «Deploying» ein Datum zeigt.

Willst du die OAC selbst steuern (eigener Name, eigene Einstellungen): CloudFront → Origin access → Create control setting, Origin type S3, Signing «Sign requests (recommended)». Dann bei der Distribution Tab Origins → Origin wählen → Edit → Origin access: «Origin access control settings (recommended)» → deine OAC wählen → Save changes.

## Schritte mit der CLI
```bash
BUCKET=firma-reports
REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. OAC anlegen
OAC_ID=$(aws cloudfront create-origin-access-control \
  --origin-access-control-config \
  Name=oac-firma-reports,SigningProtocol=sigv4,SigningBehavior=always,OriginAccessControlOriginType=s3 \
  --query OriginAccessControl.Id --output text)

# 2. Distribution-Konfiguration. Cache Policy "CachingOptimized" (verwaltete Policy, ID aus der CloudFront-Doku)
ORIGIN=$BUCKET.s3.$REGION.amazonaws.com
cat > dist.json <<EOF
{
  "CallerReference": "firma-reports-$(date +%s)",
  "Comment": "firma-reports ueber OAC",
  "Enabled": true,
  "DefaultRootObject": "index.html",
  "Origins": {
    "Quantity": 1,
    "Items": [{
      "Id": "s3-firma-reports",
      "DomainName": "$ORIGIN",
      "S3OriginConfig": { "OriginAccessIdentity": "" },
      "OriginAccessControlId": "$OAC_ID"
    }]
  },
  "DefaultCacheBehavior": {
    "TargetOriginId": "s3-firma-reports",
    "ViewerProtocolPolicy": "redirect-to-https",
    "CachePolicyId": "658327ea-f89d-4fab-a63d-7e88639e58f6",
    "AllowedMethods": {
      "Quantity": 2, "Items": ["GET", "HEAD"],
      "CachedMethods": { "Quantity": 2, "Items": ["GET", "HEAD"] }
    }
  },
  "CustomErrorResponses": {
    "Quantity": 1,
    "Items": [{ "ErrorCode": 403, "ResponsePagePath": "/index.html", "ResponseCode": "200" }]
  }
}
EOF
python3 -m json.tool dist.json > /dev/null && echo "JSON ok"
# CustomErrorResponses nur drinlassen, wenn die Aufgabe es verlangt

# 3. Distribution anlegen, ID und ARN merken
DIST_ID=$(aws cloudfront create-distribution --distribution-config file://dist.json \
  --query Distribution.Id --output text)
DIST_DOMAIN=$(aws cloudfront get-distribution --id $DIST_ID --query Distribution.DomainName --output text)
DIST_ARN=arn:aws:cloudfront::$KONTO:distribution/$DIST_ID

# 4. Bucket Policy: nur diese Distribution darf lesen
cat > oac-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "AllowCloudFrontServicePrincipalReadOnly",
    "Effect": "Allow",
    "Principal": { "Service": "cloudfront.amazonaws.com" },
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::$BUCKET/*",
    "Condition": { "StringEquals": { "AWS:SourceArn": "$DIST_ARN" } }
  }]
}
EOF
python3 -m json.tool oac-policy.json > /dev/null && echo "JSON ok"
aws s3api put-bucket-policy --bucket $BUCKET --policy file://oac-policy.json

# 5. Warten, bis die Distribution ausgerollt ist (dauert einige Minuten)
aws cloudfront wait distribution-deployed --id $DIST_ID
echo "https://$DIST_DOMAIN/"
```

### Bucket mit SSE-KMS
Ist der Bucket mit einem eigenen KMS-Key verschlüsselt, braucht CloudFront zusätzlich Rechte in der **Key Policy**. Statement aus der CloudFront-Doku, in die Key Policy einfügen:
```json
{
  "Sid": "AllowCloudFrontServicePrincipalSSE-KMS",
  "Effect": "Allow",
  "Principal": { "Service": ["cloudfront.amazonaws.com"] },
  "Action": ["kms:Decrypt", "kms:Encrypt", "kms:GenerateDataKey*"],
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "AWS:SourceArn": "arn:aws:cloudfront::111122223333:distribution/<DIST_ID>"
    }
  }
}
```
Mit dem AWS managed Key `aws/s3` geht das nicht, dessen Key Policy kannst du nicht ändern. Darum für Buckets hinter CloudFront einen eigenen Key nehmen.

## Prüfen, ob es geht
```bash
curl -s -o /dev/null -w '%{http_code}\n' https://$DIST_DOMAIN/
# erwartet: 200 (index.html ueber Default Root Object)

curl -s https://$DIST_DOMAIN/ | head -5
# erwartet: dein eigener Inhalt aus index.html

curl -s -o /dev/null -w '%{http_code}\n' https://$BUCKET.s3.eu-central-1.amazonaws.com/index.html
# erwartet: 403 (direkt am Bucket gesperrt)

curl -s -o /dev/null -w '%{http_code}\n' -L http://$DIST_DOMAIN/
# erwartet: 200 nach Weiterleitung auf https

aws s3api get-public-access-block --bucket firma-reports
# erwartet: alle vier true
```

## Typische Fehler
- 403 AccessDenied über CloudFront → Bucket Policy fehlt, hat die falsche Distribution-ARN oder `Resource` ohne `/*` → Policy aus Schritt 4 mit der richtigen `$DIST_ARN`.
- 403 bei SSE-KMS-Bucket trotz richtiger Bucket Policy → Key Policy erlaubt CloudFront nicht → Statement oben in die Key Policy.
- `/` liefert 403, `/index.html` geht → Default Root Object fehlt → `index.html` eintragen (ohne `/`).
- Bucket Policy fehlt (bei OAC, die du nachträglich von Hand an den Origin hängst, setzt du die Policy laut Doku selbst) → Policy aus Schritt 4 im CLI-Teil von Hand setzen.
- OAC lässt sich nicht wählen → Origin ist der `s3-website`-Endpunkt → normalen Bucket als Origin wählen.
- Änderungen nicht sichtbar → Distribution noch «Deploying» oder alte Version im Cache → warten bzw. [invalidation.md](invalidation.md).
- Bucket öffentlich gemacht, damit es geht → das ist nicht verlangt → Block Public Access bleibt an, nur OAC plus gescopte Bucket Policy.

## Aufräumen
Reihenfolge laut CloudFront-Doku: zuerst die Distribution, dann den Bucket.
```bash
# 1. Distribution deaktivieren: Konfiguration holen, Enabled auf false, mit ETag zurueckschreiben
ETAG=$(aws cloudfront get-distribution-config --id $DIST_ID --query ETag --output text)
aws cloudfront get-distribution-config --id $DIST_ID --query DistributionConfig > cfg.json
python3 -c "import json;c=json.load(open('cfg.json'));c['Enabled']=False;json.dump(c,open('cfg.json','w'))"
aws cloudfront update-distribution --id $DIST_ID --distribution-config file://cfg.json --if-match $ETAG
aws cloudfront wait distribution-deployed --id $DIST_ID

# 2. Distribution loeschen (neues ETag holen)
ETAG=$(aws cloudfront get-distribution-config --id $DIST_ID --query ETag --output text)
aws cloudfront delete-distribution --id $DIST_ID --if-match $ETAG

# 3. OAC loeschen
ETAG=$(aws cloudfront get-origin-access-control --id $OAC_ID --query ETag --output text)
aws cloudfront delete-origin-access-control --id $OAC_ID --if-match $ETAG
```
4. Bucket Policy entfernen, Bucket leeren und löschen.

## Passende Policys
- [../../Policy/s3/s3-bucket-policy-cloudfront-oac.md](../../Policy/s3/s3-bucket-policy-cloudfront-oac.md)
- [../../Policy/secrets-ssm-kms/kms-key-policy-dienst.md](../../Policy/secrets-ssm-kms/kms-key-policy-dienst.md)
- [../../Policy/cloudfront/cloudfront-invalidation.md](../../Policy/cloudfront/cloudfront-invalidation.md)
