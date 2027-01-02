# Schlüssel AWS

**Stichwörter:** kms, key policy, service principal, cloudwatch logs, kms:viaservice, verschlüsselte logs, Schlüssel: AWS-Dienst darf ihn benutzen

## Wofür

Ein AWS-Dienst darf den Key verwenden, hier CloudWatch Logs.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "LogsDarfVerschluesseln",
      "Effect": "Allow",
      "Principal": {
        "Service": "logs.REGION.amazonaws.com"
      },
      "Action": [
        "kms:Encrypt",
        "kms:Decrypt",
        "kms:ReEncrypt*",
        "kms:GenerateDataKey*",
        "kms:Describe*"
      ],
      "Resource": "*",
      "Condition": {
        "ArnLike": {
          "kms:EncryptionContext:aws:logs:arn": "arn:aws:logs:REGION:KONTO-ID:*"
        }
      }
    }
  ]
}
```

## Darauf achten

Kommt zusätzlich zum Standard-Statement in die Key Policy. Der Principal für CloudWatch Logs enthält die Region.

## Beispiel ausgefüllt

CloudWatch Logs in eu-central-1 darf Log Groups von Konto 111122223333 verschlüsseln.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "LogsDarfVerschluesseln",
      "Effect": "Allow",
      "Principal": {
        "Service": "logs.eu-central-1.amazonaws.com"
      },
      "Action": [
        "kms:Encrypt",
        "kms:Decrypt",
        "kms:ReEncrypt*",
        "kms:GenerateDataKey*",
        "kms:Describe*"
      ],
      "Resource": "*",
      "Condition": {
        "ArnLike": {
          "kms:EncryptionContext:aws:logs:arn": "arn:aws:logs:eu-central-1:111122223333:*"
        }
      }
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
