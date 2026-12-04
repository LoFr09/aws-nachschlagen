# S3: nur schreiben unter einem Präfix

**Stichwörter:** s3, putobject, schreiben, upload, präfix, prefix, ordner, reports, least privilege, sprint 2

## Wofür

Erlaubt genau das Ablegen von Objekten unter `reports/`, sonst nichts in S3.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NurSchreiben",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::BUCKET/reports/*"
    }
  ]
}
```

## Darauf achten

Objekt-ARN mit `/*` am Ende, nicht nur der Bucket. Keine weitere S3-Aktion.

## Beispiel ausgefüllt

Schreiben nur nach `firma-reports/reports/…`. Ein Upload nach `firma-reports/andere/…` wird abgelehnt.

Eingesetzt: Bucket `firma-reports`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NurSchreiben",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::firma-reports/reports/*"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
