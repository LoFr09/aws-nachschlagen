# S3 lesen

**Stichwörter:** ec2, instance profile, s3, getobject, user data, aws s3 cp, EC2-Rolle, Instanz, Server darf Dateien aus S3 lesen

## Wofür

Eine Instanz holt z. B. ihre Webseite aus einem Bucket.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::BUCKET"
    },
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::BUCKET/website/*"
    }
  ]
}
```

## Darauf achten

Auf der Instanz dann ohne Schlüssel: `aws s3 cp s3://BUCKET/website/index.html /var/www/html/`.

## Beispiel ausgefüllt

Die Instanz darf nur `firma-reports/website/…` lesen.

Eingesetzt: Bucket `firma-reports`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::firma-reports"
    },
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::firma-reports/website/*"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
