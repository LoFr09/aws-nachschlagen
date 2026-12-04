# S3: jeder Benutzer nur sein eigener Ordner

**Stichwörter:** s3, home ordner, aws:username, s3:prefix, listbucket, pro benutzer, variable

## Wofür

Jeder IAM-Benutzer sieht und bearbeitet nur `home/<sein Name>/`.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EigenenOrdnerAuflisten",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::BUCKET",
      "Condition": {
        "StringLike": {
          "s3:prefix": [
            "home/${aws:username}/*"
          ]
        }
      }
    },
    {
      "Sid": "EigeneObjekte",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::BUCKET/home/${aws:username}/*"
    }
  ]
}
```

## Darauf achten

`${aws:username}` funktioniert nur bei IAM-Benutzern, nicht bei Rollen.

## Beispiel ausgefüllt

Benutzer `anna` darf nur `firma-reports/home/anna/…` sehen und ändern.

Eingesetzt: Bucket `firma-reports`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EigenenOrdnerAuflisten",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::firma-reports",
      "Condition": {
        "StringLike": {
          "s3:prefix": [
            "home/${aws:username}/*"
          ]
        }
      }
    },
    {
      "Sid": "EigeneObjekte",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::firma-reports/home/${aws:username}/*"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
