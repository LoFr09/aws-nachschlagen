# S3: auflisten, lesen, schreiben, löschen

**Stichwörter:** s3, listbucket, getobject, putobject, deleteobject, vollzugriff auf einen bucket

## Wofür

Voller Arbeitszugriff auf einen einzelnen Bucket.

## JSON / Code

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Auflisten",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::BUCKET"
    },
    {
      "Sid": "Objekte",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::BUCKET/*"
    }
  ]
}
```

## Darauf achten

`ListBucket` gehört auf den Bucket-ARN (ohne `/*`), die Objekt-Aktionen auf `BUCKET/*`. Das ist der häufigste Fehler.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
