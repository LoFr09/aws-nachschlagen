[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Origin Failover mit einer Origin Group

**Dienst:** CloudFront · **Stichwörter:** cloudfront, origin group, origin failover, zweiter bucket, ausfallsicherheit, primary, secondary, statuscodes, 500, 502, 503, 504, hochverfügbar, zweite region

## Ziel
Liefert der erste Bucket einen Fehler, holt CloudFront die Datei aus einem zweiten Bucket in einer anderen Region.

## Voraussetzungen
- [Distribution vor privatem S3-Bucket mit OAC](distribution-vor-privatem-s3-mit-oac.md), Bucket `firma-reports`. Er ist der Primary.
- `jq` (in der CloudShell vorhanden).
- Beide Buckets brauchen denselben Inhalt. Dauerhaft: [S3 Replikation](../s3/replikation.md).

## Schritte in der Konsole
1. S3 → Region `eu-west-1` → **Create bucket** → Name `firma-reports-zweit-111122223333`, privat lassen → **Create bucket**. Gleiche Dateien hochladen → **Upload**.
2. CloudFront → Distribution → **Origins** → **Create origin** → zweiter Bucket, **Origin access control settings** → vorhandene OAC → **Create origin**.
3. Angezeigte Bucket Policy kopieren und beim zweiten Bucket unter **Permissions** → **Bucket policy** → **Edit** einfügen → **Save changes**.
4. **Origins** → **Create origin group** → beide Origins hinzufügen, `firma-reports` zuoberst.
5. Name `firma-gruppe`, Failover criteria: `403`, `404`, `500`, `502`, `503`, `504` → **Create origin group**.
6. **Behaviors** → Default (`*`) → **Edit** → Origin and origin groups: `firma-gruppe`. Allowed methods **GET, HEAD** → **Save changes**.

## Schritte mit der CLI
```bash
# 1. Distribution wählen
aws cloudfront list-distributions \
  --query 'DistributionList.Items[].[Id,DomainName,Comment]' --output table
DIST_ID=E1ABCDEFGHIJKL    # ID aus der Tabelle
DIST_DOMAIN=$(aws cloudfront get-distribution --id $DIST_ID \
  --query Distribution.DomainName --output text)
KONTO=$(aws sts get-caller-identity --query Account --output text)
BUCKET1=firma-reports
BUCKET2=firma-reports-zweit-$KONTO

# 2. Zweiter Bucket mit gleichem Inhalt
aws s3api create-bucket --bucket $BUCKET2 --region eu-west-1 \
  --create-bucket-configuration LocationConstraint=eu-west-1
aws s3 sync s3://$BUCKET1 s3://$BUCKET2 --source-region eu-central-1 --region eu-west-1

# 3. Die Distribution darf den zweiten Bucket lesen
cat > bucket2-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "AllowCloudFrontServicePrincipalReadOnly",
    "Effect": "Allow",
    "Principal": { "Service": "cloudfront.amazonaws.com" },
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::$BUCKET2/*",
    "Condition": { "StringEquals": {
      "AWS:SourceArn": "arn:aws:cloudfront::$KONTO:distribution/$DIST_ID" } }
  }]
}
EOF
aws s3api put-bucket-policy --bucket $BUCKET2 --region eu-west-1 --policy file://bucket2-policy.json

# 4. Origin, Origin Group und Behavior eintragen. Die OAC wird vom ersten Origin übernommen.
ETAG=$(aws cloudfront get-distribution-config --id $DIST_ID --query ETag --output text)
aws cloudfront get-distribution-config --id $DIST_ID --query DistributionConfig > vorher.json
jq --arg dom "$BUCKET2.s3.eu-west-1.amazonaws.com" '
  .DefaultCacheBehavior.TargetOriginId as $erst
  | (.Origins.Items[] | select(.Id == $erst)) as $o
  | .Origins.Items += [ $o + { "Id": "s3-zweit", "DomainName": $dom } ]
  | .Origins.Quantity = (.Origins.Items | length)
  | .OriginGroups = { "Quantity": 1, "Items": [ {
      "Id": "firma-gruppe",
      "FailoverCriteria": { "StatusCodes": { "Quantity": 6, "Items": [403, 404, 500, 502, 503, 504] } },
      "Members": { "Quantity": 2, "Items": [ { "OriginId": $erst }, { "OriginId": "s3-zweit" } ] }
    } ] }
  | .DefaultCacheBehavior.TargetOriginId = "firma-gruppe"' vorher.json > neu.json
aws cloudfront update-distribution --id $DIST_ID --if-match $ETAG \
  --distribution-config file://neu.json --query Distribution.Status
aws cloudfront wait distribution-deployed --id $DIST_ID
```

## Prüfen, ob es geht
Eine Datei nur in den zweiten Bucket legen und über CloudFront abrufen:
```bash
echo "aus dem zweiten Bucket" > failover.txt
aws s3 cp failover.txt s3://$BUCKET2/failover.txt --region eu-west-1
curl -s https://$DIST_DOMAIN/failover.txt
```
Erwartet: `aus dem zweiten Bucket`. Der erste Bucket meldet 403, CloudFront wechselt zum zweiten.

## Typische Fehler
- Kein Wechsel bei fehlender Datei → privater S3-Bucket meldet `403`. Dieser Code muss in den Failover criteria stehen.
- `403` auch vom zweiten Bucket → Bucket Policy fehlt oder nennt eine andere Distribution.
- Formulare (POST) wechseln nicht → Failover gibt es nur für GET, HEAD und OPTIONS.
- Origin Group angelegt, nichts passiert → das Behavior zeigt noch auf den einzelnen Origin.
- Wechsel dauert lange → CloudFront versucht es 3-mal mit je 10 Sekunden. Beim Origin **Connection attempts** und **Connection timeout** senken.

## Aufräumen
```bash
ETAG=$(aws cloudfront get-distribution-config --id $DIST_ID --query ETag --output text)
aws cloudfront update-distribution --id $DIST_ID --if-match $ETAG \
  --distribution-config file://vorher.json --query Distribution.Status
aws cloudfront wait distribution-deployed --id $DIST_ID
aws s3 rm s3://$BUCKET2 --recursive --region eu-west-1
aws s3api delete-bucket --bucket $BUCKET2 --region eu-west-1
```

## Mehr dazu
- AWS: [Origin Failover](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/high_availability_origin_failover.html)
- [Failover mit Route 53](../route53/health-check-und-failover-routing.md)
- [Policy: Bucket für CloudFront](../../Policy/s3/s3-bucket-policy-cloudfront-oac.md)
