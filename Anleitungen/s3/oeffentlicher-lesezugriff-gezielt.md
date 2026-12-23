[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Nur einen Ordner im Bucket öffentlich lesbar machen

**Dienst:** S3 · **Stichwörter:** s3, öffentlich, public read, public access, block public access, bucket policy, präfix, ordner freigeben, anonym lesen, AccessDenied, 403, BlockPublicPolicy, RestrictPublicBuckets

## Ziel
Alles unter `public/` ist für jeden lesbar. Der Rest des Buckets bleibt privat.

## Voraussetzungen
- Bucket mit einer Datei unter `public/` und einer unter `intern/`.
- Verlangt die Aufgabe «nicht öffentlich», nimm [CloudFront mit OAC](../cloudfront/distribution-vor-privatem-s3-mit-oac.md).

## Schritte in der Konsole
1. S3 → **General purpose buckets** → Bucket öffnen → Tab **Permissions**.
2. **Block public access (bucket settings)** → **Edit**.
3. **Block all public access** abwählen.
4. Die zwei Haken zu **ACLs** wieder setzen, die zwei zu **policies** leer lassen.
5. **Save changes** und bestätigen.
6. **Bucket policy** → **Edit** → Policy unten einfügen → **Save changes**.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NurPublicLesen",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::firma-reports/public/*"
    }
  ]
}
```

## Schritte mit der CLI
```bash
BUCKET=firma-reports

# 1. Testdateien
echo "offen" > offen.txt
echo "geheim" > geheim.txt
aws s3 cp offen.txt s3://$BUCKET/public/offen.txt
aws s3 cp geheim.txt s3://$BUCKET/intern/geheim.txt

# 2. Öffentliche Policys zulassen, öffentliche ACLs weiter sperren
aws s3api put-public-access-block --bucket $BUCKET \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=false,RestrictPublicBuckets=false

# 3. Policy nur für public/ (ersetzt eine bestehende Policy)
cat > public-lesen.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NurPublicLesen",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::$BUCKET/public/*"
    }
  ]
}
EOF
aws s3api put-bucket-policy --bucket $BUCKET --policy file://public-lesen.json
```

## Prüfen, ob es geht
```bash
URL=https://$BUCKET.s3.eu-central-1.amazonaws.com
curl -s -o /dev/null -w "%{http_code}\n" $URL/public/offen.txt    # erwartet: 200
curl -s -o /dev/null -w "%{http_code}\n" $URL/intern/geheim.txt   # erwartet: 403
```

## Typische Fehler
- `AccessDenied` beim Setzen der Policy → `BlockPublicPolicy` ist noch an, Schritt 2 zuerst.
- Trotz Policy 403 → Sperre auf Kontoebene: S3 → **Block Public Access settings for this account**.
- Auch `intern/` ist offen → Resource endet auf `/*` statt `/public/*`.
- 403 statt 404 → Dateiname falsch. Ohne `s3:ListBucket` sagt S3 nicht, dass die Datei fehlt.

## Aufräumen
```bash
aws s3api delete-bucket-policy --bucket $BUCKET
aws s3api put-public-access-block --bucket $BUCKET \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
aws s3 rm s3://$BUCKET/public/offen.txt
aws s3 rm s3://$BUCKET/intern/geheim.txt
```

## Mehr dazu
- [AWS: Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)
- [AWS: Öffentlichen Zugriff erlauben](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteAccessPermissionsReqd.html)
- [Website im Bucket](static-website-hosting.md)
- [Policy: öffentlich lesen](../../Policy/s3/s3-bucket-policy-oeffentlich-lesen.md)
