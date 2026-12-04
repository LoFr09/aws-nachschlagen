# CloudFront: Cache leeren (Invalidation)

**Stichwörter:** cloudfront, invalidation, cache leeren, createinvalidation, deploy

## Wofür

Nach einem Upload den Cache einer Distribution leeren.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "cloudfront:CreateInvalidation",
        "cloudfront:GetInvalidation"
      ],
      "Resource": "arn:aws:cloudfront::KONTO-ID:distribution/DISTRIBUTIONS-ID"
    }
  ]
}
```

## Darauf achten

CloudFront-ARNs haben keine Region. Befehl: `aws cloudfront create-invalidation --distribution-id DISTRIBUTIONS-ID --paths "/*"`.

## Beispiel ausgefüllt

Nur Distribution `E1A2B3C4D5E6F7`.

Eingesetzt: Konto `111122223333`, Distribution `E1A2B3C4D5E6F7`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "cloudfront:CreateInvalidation",
        "cloudfront:GetInvalidation"
      ],
      "Resource": "arn:aws:cloudfront::111122223333:distribution/E1A2B3C4D5E6F7"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
