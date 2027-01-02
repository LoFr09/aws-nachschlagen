# Eine Datei

**Stichwörter:** s3, getobject, einzelne datei, genau ein objekt, config, key, Darf nur eine einzige Datei lesen

## Wofür

Nur eine einzige Datei freigeben.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::BUCKET/config/app.json"
    }
  ]
}
```

## Darauf achten

Kein `*`, dann gilt es für genau diesen Key.

## Beispiel ausgefüllt

Nur `firma-reports/config/app.json` darf gelesen werden, sonst nichts.

Eingesetzt: Bucket `firma-reports`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::firma-reports/config/app.json"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
