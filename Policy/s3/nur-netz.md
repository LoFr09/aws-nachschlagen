# Nur Netz

**Stichwörter:** s3, vpc endpoint, gateway endpoint, aws:sourcevpce, privat, deny, Policy, Bucket: nur aus dem eigenen Netz

## Wofür

Zugriff auf den Bucket nur über einen bestimmten VPC Endpoint.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NurUeberEndpoint",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::BUCKET",
        "arn:aws:s3:::BUCKET/*"
      ],
      "Condition": {
        "StringNotEquals": {
          "aws:SourceVpce": "VPCE-ID"
        }
      }
    }
  ]
}
```

## Darauf achten

Sperrt auch dich in der Konsole aus. Erst testen, dann anwenden. Mit `aws:SourceVpc` statt `aws:SourceVpce` gilt es für die ganze VPC.

## Beispiel ausgefüllt

Nur Anfragen über Endpoint `vpce-0a1b2c3d4e5f67890` kommen an `firma-reports`.

Eingesetzt: Bucket `firma-reports`, VPC Endpoint `vpce-0a1b2c3d4e5f67890`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NurUeberEndpoint",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::firma-reports",
        "arn:aws:s3:::firma-reports/*"
      ],
      "Condition": {
        "StringNotEquals": {
          "aws:SourceVpce": "vpce-0a1b2c3d4e5f67890"
        }
      }
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
