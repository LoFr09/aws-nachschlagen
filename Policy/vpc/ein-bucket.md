# Ein Bucket

**Stichwörter:** vpc endpoint, gateway endpoint, endpoint policy, s3, privat, privatelink, Ohne Internet nur auf einen Bucket

## Wofür

Über den S3-Endpoint der VPC ist nur ein Bucket erreichbar.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::BUCKET",
        "arn:aws:s3:::BUCKET/*"
      ]
    }
  ]
}
```

## Darauf achten

Die Endpoint Policy begrenzt nur, sie gibt keine Rechte. Die IAM-Rolle braucht die Rechte trotzdem. Für Amazon-Linux-Pakete über den Endpoint zusätzlich die Repo-Buckets erlauben.

## Beispiel ausgefüllt

Instanzen in der VPC erreichen über den Endpoint nur `firma-reports`.

Eingesetzt: Bucket `firma-reports`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::firma-reports",
        "arn:aws:s3:::firma-reports/*"
      ]
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
