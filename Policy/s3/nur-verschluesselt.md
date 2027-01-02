# Nur verschlüsselt

**Stichwörter:** s3, verschlüsselung, sse-kms, server-side-encryption, deny, putobject, kms, Policy, Upload, KMS-Verschlüsselung, Bucket: nur verschlüsselt hochladen (KMS)

## Wofür

Lehnt Uploads ab, die nicht mit SSE-KMS verschlüsselt werden.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NurKMS",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::BUCKET/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-server-side-encryption": "aws:kms"
        }
      }
    }
  ]
}
```

## Darauf achten

Einfacher und meist genug: Default Encryption des Buckets auf SSE-KMS stellen. Diese Policy erzwingt, dass der Client es selbst angibt.

## Beispiel ausgefüllt

Jeder Upload nach `firma-reports` ohne Header `x-amz-server-side-encryption: aws:kms` scheitert.

Eingesetzt: Bucket `firma-reports`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NurKMS",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::firma-reports/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-server-side-encryption": "aws:kms"
        }
      }
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
