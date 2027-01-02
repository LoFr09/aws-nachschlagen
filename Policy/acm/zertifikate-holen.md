# Zertifikate holen

**Stichwörter:** acm, zertifikat, certificate, https, tls, requestcertificate, Darf Zertifikate holen und ansehen

## Wofür

Zertifikate anfordern und den Status prüfen.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "acm:RequestCertificate",
        "acm:ListCertificates"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": "acm:DescribeCertificate",
      "Resource": "arn:aws:acm:REGION:KONTO-ID:certificate/*"
    }
  ]
}
```

## Darauf achten

Für CloudFront muss das Zertifikat in **us-east-1** liegen, für einen ALB in der Region des ALB.

## Beispiel ausgefüllt

Eingesetzt: Konto `111122223333`, Region `eu-central-1`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "acm:RequestCertificate",
        "acm:ListCertificates"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": "acm:DescribeCertificate",
      "Resource": "arn:aws:acm:eu-central-1:111122223333:certificate/*"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
