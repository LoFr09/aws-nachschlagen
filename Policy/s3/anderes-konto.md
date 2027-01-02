# Anderes Konto

**Stichwörter:** s3, cross account, anderes konto, bucket policy, principal aws, Bucket: anderes Konto darf lesen

## Wofür

Ein fremdes Konto darf den Bucket auflisten und lesen.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "FremdesKontoListe",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::ANDERES-KONTO:root"
      },
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::BUCKET"
    },
    {
      "Sid": "FremdesKontoLesen",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::ANDERES-KONTO:root"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::BUCKET/*"
    }
  ]
}
```

## Darauf achten

Im fremden Konto braucht der Benutzer zusätzlich eine IAM-Policy mit denselben Rechten.

## Beispiel ausgefüllt

Konto 444455556666 darf `firma-reports` lesen.

Eingesetzt: fremdes Konto `444455556666`, Bucket `firma-reports`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "FremdesKontoListe",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::444455556666:root"
      },
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::firma-reports"
    },
    {
      "Sid": "FremdesKontoLesen",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::444455556666:root"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::firma-reports/*"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
