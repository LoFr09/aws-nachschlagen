[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Bucket nur über HTTPS erlauben

**Dienst:** S3 · **Stichwörter:** s3, bucket policy, https, tls, http verbieten, aws:SecureTransport, encryption in transit, verschlüsselung unterwegs, deny, AccessDenied, put-bucket-policy, s3-bucket-ssl-requests-only

## Ziel
Jeder Zugriff auf den Bucket ohne HTTPS wird abgelehnt.

## Voraussetzungen
Bucket vorhanden: [bucket-privat-versioning-verschluesselung.md](bucket-privat-versioning-verschluesselung.md).

## Schritte in der Konsole
1. S3 → **General purpose buckets** → Bucket öffnen.
2. Tab **Permissions** → **Bucket policy** → **Edit**.
3. Policy unten einfügen, Bucket-Name an beiden Stellen anpassen. Steht schon eine da: nur das Statement ergänzen.
4. **Save changes**.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NurHTTPS",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::firma-reports",
        "arn:aws:s3:::firma-reports/*"
      ],
      "Condition": { "Bool": { "aws:SecureTransport": "false" } }
    }
  ]
}
```

## Schritte mit der CLI
```bash
BUCKET=firma-reports

# 1. Gibt es schon eine Policy? put-bucket-policy ersetzt sie ganz.
aws s3api get-bucket-policy --bucket $BUCKET --query Policy --output text

# 2. Policy schreiben
cat > nur-https.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NurHTTPS",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": ["arn:aws:s3:::$BUCKET", "arn:aws:s3:::$BUCKET/*"],
      "Condition": { "Bool": { "aws:SecureTransport": "false" } }
    }
  ]
}
EOF

# 3. Setzen
aws s3api put-bucket-policy --bucket $BUCKET --policy file://nur-https.json
```
`NoSuchBucketPolicy` bei Schritt 1 heisst: noch keine Policy da.

## Prüfen, ob es geht
```bash
# HTTPS: klappt
aws s3api list-objects-v2 --bucket $BUCKET --max-items 1

# HTTP: AccessDenied
aws s3api list-objects-v2 --bucket $BUCKET --max-items 1 \
  --endpoint-url http://s3.eu-central-1.amazonaws.com
```

## Typische Fehler
- Objekte gehen weiter über HTTP → zweite Resource mit `/*` fehlt.
- Alles gesperrt, auch HTTPS → `"true"` statt `"false"` in der Condition.
- Nach dem Setzen fehlt ein anderer Zugriff → alte Policy überschrieben, Statements zusammenführen.
- `MalformedPolicy` → Bucket-Name in der Resource stimmt nicht.

## Aufräumen
```bash
aws s3api delete-bucket-policy --bucket $BUCKET
```
Löscht die ganze Policy. Bei mehreren Statements nur `NurHTTPS` herausnehmen.

## Mehr dazu
- [AWS: Bucket Policy Beispiele](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-bucket-policies.html)
- [Policy: nur HTTPS](../../Policy/s3/s3-bucket-policy-nur-https.md)
