# CloudTrail speichern

**Stichwörter:** s3, cloudtrail, trail, audit, bucket policy, bucket-owner-full-control, Logs, Bucket: CloudTrail darf speichern

## Wofür

Bucket für die Logs eines Trails.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AclPruefen",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudtrail.amazonaws.com"
      },
      "Action": "s3:GetBucketAcl",
      "Resource": "arn:aws:s3:::BUCKET",
      "Condition": {
        "StringEquals": {
          "aws:SourceArn": "arn:aws:cloudtrail:REGION:KONTO-ID:trail/TRAIL"
        }
      }
    },
    {
      "Sid": "Schreiben",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudtrail.amazonaws.com"
      },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::BUCKET/AWSLogs/KONTO-ID/*",
      "Condition": {
        "StringEquals": {
          "s3:x-amz-acl": "bucket-owner-full-control",
          "aws:SourceArn": "arn:aws:cloudtrail:REGION:KONTO-ID:trail/TRAIL"
        }
      }
    }
  ]
}
```

## Darauf achten

Wenn du den Bucket in der CloudTrail-Konsole neu anlegen lässt, setzt sie die Policy selbst.

## Beispiel ausgefüllt

Trail `firma-trail` schreibt nach `firma-reports/AWSLogs/111122223333/`.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Bucket `firma-reports`, CloudTrail-Trail `firma-trail`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AclPruefen",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudtrail.amazonaws.com"
      },
      "Action": "s3:GetBucketAcl",
      "Resource": "arn:aws:s3:::firma-reports",
      "Condition": {
        "StringEquals": {
          "aws:SourceArn": "arn:aws:cloudtrail:eu-central-1:111122223333:trail/firma-trail"
        }
      }
    },
    {
      "Sid": "Schreiben",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudtrail.amazonaws.com"
      },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::firma-reports/AWSLogs/111122223333/*",
      "Condition": {
        "StringEquals": {
          "s3:x-amz-acl": "bucket-owner-full-control",
          "aws:SourceArn": "arn:aws:cloudtrail:eu-central-1:111122223333:trail/firma-trail"
        }
      }
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
