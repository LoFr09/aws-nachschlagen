# KMS: Schlüssel benutzen

**Stichwörter:** kms, verschlüsseln, entschlüsseln, decrypt, encrypt, generatedatakey, customer managed key

## Wofür

Erlaubt das Ver- und Entschlüsseln mit einem eigenen Key.

## JSON / Code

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

Die Key Policy des Schlüssels muss IAM-Policys zulassen. Bei der Standard-Key-Policy ist das der Fall.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
