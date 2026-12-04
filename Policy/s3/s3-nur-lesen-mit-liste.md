# S3: Bucket nur lesen (auflisten und herunterladen)

**Stichwörter:** s3, read only, nur lesen, listbucket, getobject, auflisten

## Wofür

Lesezugriff auf einen Bucket inklusive Inhaltsverzeichnis.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Auflisten",
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket",
        "s3:GetBucketLocation"
      ],
      "Resource": "arn:aws:s3:::BUCKET"
    },
    {
      "Sid": "Lesen",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::BUCKET/*"
    }
  ]
}
```

## Beispiel ausgefüllt

Inhalt von `firma-reports` sehen und herunterladen, nichts ändern.

Eingesetzt: Bucket `firma-reports`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Auflisten",
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket",
        "s3:GetBucketLocation"
      ],
      "Resource": "arn:aws:s3:::firma-reports"
    },
    {
      "Sid": "Lesen",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::firma-reports/*"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
