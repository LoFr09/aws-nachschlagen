# Nur Region

**Stichwörter:** aws:requestedregion, region sperren, deny, region einschränken, Alle, Dienste, Nur in einer Region erlaubt

## Wofür

Alles ausserhalb einer Region verbieten.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NurEineRegion",
      "Effect": "Deny",
      "NotAction": [
        "iam:*",
        "sts:*",
        "cloudfront:*",
        "route53:*",
        "support:*",
        "organizations:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": "REGION"
        }
      }
    }
  ]
}
```

## Darauf achten

Globale Dienste (IAM, CloudFront, Route 53 …) laufen über us-east-1 und sind deshalb mit `NotAction` ausgenommen.

## Beispiel ausgefüllt

Nur eu-central-1.

Eingesetzt: Region `eu-central-1`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NurEineRegion",
      "Effect": "Deny",
      "NotAction": [
        "iam:*",
        "sts:*",
        "cloudfront:*",
        "route53:*",
        "support:*",
        "organizations:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": "eu-central-1"
        }
      }
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
