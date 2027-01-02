# Nur HTTPS

**Stichwörter:** s3, bucket policy, https, tls, securetransport, verschlüsselung in transit, deny, Bucket: nur mit HTTPS

## Wofür

Verbietet jeden Zugriff ohne HTTPS.

## Vorlage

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
        "arn:aws:s3:::BUCKET",
        "arn:aws:s3:::BUCKET/*"
      ],
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    }
  ]
}
```

## Darauf achten

Bucket Policy (Bucket → Permissions), keine IAM-Policy. Deny mit `s3:*` ist hier richtig.

## Beispiel ausgefüllt

Jeder HTTP-Zugriff auf `firma-reports` wird abgelehnt, HTTPS geht.

Eingesetzt: Bucket `firma-reports`.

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
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
