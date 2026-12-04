# S3 Bucket Policy: nur HTTPS

**Stichwörter:** s3, bucket policy, https, tls, securetransport, verschlüsselung in transit, deny

## Wofür

Verbietet jeden Zugriff ohne HTTPS.

## JSON / Code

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

Das ist eine Bucket Policy (Bucket → Permissions), keine IAM-Policy. Ein Deny mit `s3:*` ist hier richtig.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
