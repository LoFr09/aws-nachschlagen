# S3 Bucket Policy: Zugriff nur über CloudFront (OAC)

**Stichwörter:** s3, cloudfront, oac, origin access control, statische webseite, privat

## Wofür

Bucket bleibt privat, nur die eine CloudFront-Distribution darf lesen.

## JSON / Code

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudFrontServicePrincipal",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudfront.amazonaws.com"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::BUCKET/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::KONTO-ID:distribution/DISTRIBUTIONS-ID"
        }
      }
    }
  ]
}
```

## Darauf achten

Die CloudFront-Konsole zeigt diese Policy nach dem Anlegen der OAC zum Kopieren an. Block Public Access bleibt an.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
