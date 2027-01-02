# Ohne Benutzerverwaltung

**Stichwörter:** poweruser, alles ausser iam, notaction, PowerUserAccess, Darf alles ausser Benutzer verwalten

## Wofür

Volle Rechte, aber keine IAM-Änderungen.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "NotAction": [
        "iam:*",
        "organizations:*"
      ],
      "Resource": "*"
    }
  ]
}
```

## Darauf achten

Entspricht grob `PowerUserAccess`.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
