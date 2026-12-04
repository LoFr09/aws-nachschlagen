# KMS Key Policy: Standard (IAM darf entscheiden)

**Stichwörter:** kms, key policy, schlüsselrichtlinie, root, enable iam user permissions

## Wofür

Die Grundeinstellung einer Key Policy: Das Konto delegiert die Rechte an IAM.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Enable IAM User Permissions",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::KONTO-ID:root"
      },
      "Action": "kms:*",
      "Resource": "*"
    }
  ]
}
```

## Darauf achten

Ohne diese Zeile wirken IAM-Policys auf den Key nicht. In einer Key Policy steht `Resource` immer auf `*` und meint den Key selbst.

## Beispiel ausgefüllt

Eingesetzt: Konto `111122223333`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Enable IAM User Permissions",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111122223333:root"
      },
      "Action": "kms:*",
      "Resource": "*"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
