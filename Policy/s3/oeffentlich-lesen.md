# Öffentlich lesen

**Stichwörter:** s3, public, öffentlich, static website hosting, principal *, getobject, Policy, Website-Hosting, Bucket: alle dürfen lesen

## Wofür

Alle dürfen Objekte lesen, z. B. für S3 Static Website Hosting.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicRead",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::BUCKET/*"
    }
  ]
}
```

## Darauf achten

Geht nur, wenn Block Public Access für den Bucket ausgeschaltet ist. Wenn die Aufgabe «nicht öffentlich» sagt: CloudFront mit OAC nehmen.

## Beispiel ausgefüllt

Jeder im Internet kann `http://firma-reports.s3-website.eu-central-1.amazonaws.com/index.html` lesen.

Eingesetzt: Bucket `firma-reports`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicRead",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::firma-reports/*"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
