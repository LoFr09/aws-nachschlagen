# S3: Objekte lesen

**Stichwörter:** s3, getobject, lesen, download, read

## Wofür

Erlaubt das Lesen von Objekten aus einem Bucket.

## JSON / Code

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::BUCKET/*"
    }
  ]
}
```

## Darauf achten

Ohne `s3:ListBucket` gibt ein fehlendes Objekt 403 statt 404 zurück.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
