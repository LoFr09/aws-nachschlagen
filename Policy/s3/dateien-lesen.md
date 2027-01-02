# Dateien lesen

**Stichwörter:** s3, getobject, lesen, download, read, Objekte, Darf Dateien lesen

## Wofür

Erlaubt das Lesen aller Objekte eines Buckets.

## Vorlage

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

## Beispiel ausgefüllt

Alle Objekte in `firma-reports` lesen, aber nicht auflisten.

Eingesetzt: Bucket `firma-reports`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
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
