# CloudFront lesen

**Stichwörter:** s3, cloudfront, oac, origin access control, statische webseite, privat, aws:sourcearn, Policy, Zugriff, Bucket: nur CloudFront darf lesen (OAC)

## Wofür

Bucket bleibt privat, nur die eine CloudFront-Distribution darf lesen.

## Vorlage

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

## Beispiel ausgefüllt

Nur Distribution `E1A2B3C4D5E6F7` liest aus `firma-reports`, eine andere Distribution nicht.

Eingesetzt: Konto `111122223333`, Bucket `firma-reports`, Distribution `E1A2B3C4D5E6F7`.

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
      "Resource": "arn:aws:s3:::firma-reports/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::111122223333:distribution/E1A2B3C4D5E6F7"
        }
      }
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
