[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Standard Logs nach S3 schreiben

**Dienst:** CloudFront · **Stichwörter:** cloudfront, access logs, standard logging, standard logging v2, zugriffe protokollieren, s3, log delivery, put-delivery-source, put-delivery-destination, create-delivery, delivery.logs.amazonaws.com, us-east-1

## Ziel
Jeder Zugriff auf die Distribution landet als Log-Datei in einem S3-Bucket.

Gezeigt ist **Standard logging (v2)**, nicht die alte Art (legacy).

## Voraussetzungen
Eine Distribution, z. B. [vor privatem S3-Bucket](distribution-vor-privatem-s3-mit-oac.md). Für die Logs einen eigenen Bucket nehmen, nicht den der Webseite.

## Schritte in der Konsole
1. S3 → **Create bucket** → `firma-cf-logs-111122223333`, Region `eu-central-1`, privat lassen → **Create bucket**.
2. CloudFront → Distribution → Tab **Logging** → **Add** → **Amazon S3**.
3. Destination: den Bucket wählen, dahinter `/web` als Ordner.
4. **Additional settings** → Partitioning `{yyyy}/{MM}/{dd}`, Output format **JSON**.
5. Speichern. Die Bucket Policy ergänzt AWS selbst.

## Schritte mit der CLI
Alle `aws logs`-Befehle laufen in `us-east-1`, auch wenn der Bucket woanders liegt.
```bash
# 1. Distribution wählen
aws cloudfront list-distributions \
  --query 'DistributionList.Items[].[Id,DomainName,Comment]' --output table
DIST_ID=E1ABCDEFGHIJKL    # ID aus der Tabelle
DIST_DOMAIN=$(aws cloudfront get-distribution --id $DIST_ID \
  --query Distribution.DomainName --output text)
KONTO=$(aws sts get-caller-identity --query Account --output text)
LOGS=firma-cf-logs-$KONTO

# 2. Bucket
aws s3api create-bucket --bucket $LOGS --region eu-central-1 \
  --create-bucket-configuration LocationConstraint=eu-central-1

# 3. Der Log-Dienst darf schreiben
cat > logs-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "AWSLogsDeliveryWrite",
    "Effect": "Allow",
    "Principal": { "Service": "delivery.logs.amazonaws.com" },
    "Action": "s3:PutObject",
    "Resource": "arn:aws:s3:::$LOGS/*",
    "Condition": {
      "StringEquals": {
        "s3:x-amz-acl": "bucket-owner-full-control",
        "aws:SourceAccount": "$KONTO" },
      "ArnLike": { "aws:SourceArn": "arn:aws:logs:us-east-1:$KONTO:delivery-source:*" }
    }
  }]
}
EOF
aws s3api put-bucket-policy --bucket $LOGS --policy file://logs-policy.json

# 4. Quelle: die Distribution
aws logs put-delivery-source --name cf-web --log-type ACCESS_LOGS --region us-east-1 \
  --resource-arn arn:aws:cloudfront::$KONTO:distribution/$DIST_ID

# 5. Ziel: der Bucket, Ordner web
ZIEL_ARN=$(aws logs put-delivery-destination --name cf-web-s3 --output-format json --region us-east-1 \
  --delivery-destination-configuration destinationResourceArn=arn:aws:s3:::$LOGS/web \
  --query deliveryDestination.arn --output text)

# 6. Quelle und Ziel verbinden, Ordner pro Tag
DELIVERY_ID=$(aws logs create-delivery --delivery-source-name cf-web \
  --delivery-destination-arn $ZIEL_ARN --region us-east-1 \
  --s3-delivery-configuration 'suffixPath={yyyy}/{MM}/{dd}' \
  --query delivery.id --output text)
```

## Prüfen, ob es geht
```bash
aws logs describe-deliveries --region us-east-1 \
  --query 'deliveries[].[id,deliverySourceName,deliveryDestinationType]' --output table
curl -s -o /dev/null https://$DIST_DOMAIN/
aws s3 ls s3://$LOGS/web/ --recursive
```
Erwartet: eine Zeile mit `cf-web` und `S3`. Log-Dateien erscheinen verzögert, also später nochmals auflisten. Eine Datei ansehen:
```bash
DATEI=$(aws s3 ls s3://$LOGS/web/ --recursive | awk '{print $4}' | tail -1)
aws s3 cp s3://$LOGS/$DATEI - | zcat -f | head -3
```

## Typische Fehler
- Befehl findet die Distribution nicht → `--region us-east-1` fehlt.
- Keine Dateien → es gab keine Zugriffe, oder es ist noch zu früh. Änderungen am Logging wirken erst innerhalb von 12 Stunden.
- `AccessDenied` beim Schreiben → Bucket Policy fehlt, oder der Bucket ist mit dem AWS managed Key verschlüsselt. SSE-S3 nehmen.

## Aufräumen
```bash
aws logs delete-delivery --id $DELIVERY_ID --region us-east-1
aws logs delete-delivery-source --name cf-web --region us-east-1
aws logs delete-delivery-destination --name cf-web-s3 --region us-east-1
aws s3 rm s3://$LOGS --recursive
aws s3api delete-bucket --bucket $LOGS
```

## Mehr dazu
- AWS: [Standard Logging v2](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/standard-logging.html)
- AWS: [Rechte für Logs nach S3](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AWS-logs-infrastructure-V2-S3.html)
- [Lifecycle-Regel](../s3/lifecycle-regel.md) (alte Logs automatisch löschen)
