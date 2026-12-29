# Darf Schlüssel benutzen (KMS)

**Stichwörter:** kms, verschlüsseln, entschlüsseln, decrypt, encrypt, generatedatakey, customer managed key

## Wofür

Erlaubt das Ver- und Entschlüsseln mit einem eigenen Key.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "kms:Encrypt",
        "kms:Decrypt",
        "kms:GenerateDataKey"
      ],
      "Resource": "arn:aws:kms:REGION:KONTO-ID:key/KEY-ID"
    }
  ]
}
```

## Darauf achten

Die Key Policy muss IAM-Policys zulassen (siehe `Policy/secrets-ssm-kms/schluessel-standard-rechte.md`).

## Beispiel ausgefüllt

Nur Key `1234abcd-…`.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, KMS-Key `1234abcd-12ab-34cd-56ef-1234567890ab`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "kms:Encrypt",
        "kms:Decrypt",
        "kms:GenerateDataKey"
      ],
      "Resource": "arn:aws:kms:eu-central-1:111122223333:key/1234abcd-12ab-34cd-56ef-1234567890ab"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
