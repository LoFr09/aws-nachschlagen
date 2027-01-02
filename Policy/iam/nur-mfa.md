# Nur MFA

**Stichwörter:** mfa, aws:multifactorauthpresent, multifaktor, deny ohne mfa, Alle, Dienste, Nur mit zweitem Faktor erlaubt (MFA)

## Wofür

Ohne MFA-Anmeldung ist nichts erlaubt ausser MFA einrichten.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "OhneMFAVerboten",
      "Effect": "Deny",
      "NotAction": [
        "iam:CreateVirtualMFADevice",
        "iam:EnableMFADevice",
        "iam:ListMFADevices",
        "iam:GetUser",
        "sts:GetSessionToken"
      ],
      "Resource": "*",
      "Condition": {
        "BoolIfExists": {
          "aws:MultiFactorAuthPresent": "false"
        }
      }
    }
  ]
}
```

## Darauf achten

`BoolIfExists`, weil Zugriffe mit Access Keys den Schlüssel gar nicht mitschicken.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
