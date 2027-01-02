# Rollen Obergrenze

**Stichwörter:** iam, permission boundary, createrole, iam:permissionsboundary, delegieren, Darf Rollen nur mit Obergrenze erstellen

## Wofür

Jemand darf Rollen erstellen, aber nur mit einer festen Boundary.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "iam:CreateRole",
        "iam:AttachRolePolicy",
        "iam:PutRolePolicy"
      ],
      "Resource": "arn:aws:iam::KONTO-ID:role/*",
      "Condition": {
        "StringEquals": {
          "iam:PermissionsBoundary": "arn:aws:iam::KONTO-ID:policy/Grenze"
        }
      }
    }
  ]
}
```

## Darauf achten

Die Boundary `Grenze` begrenzt, was die neue Rolle maximal darf, egal welche Policy daran hängt.

## Beispiel ausgefüllt

Eingesetzt: Konto `111122223333`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "iam:CreateRole",
        "iam:AttachRolePolicy",
        "iam:PutRolePolicy"
      ],
      "Resource": "arn:aws:iam::111122223333:role/*",
      "Condition": {
        "StringEquals": {
          "iam:PermissionsBoundary": "arn:aws:iam::111122223333:policy/Grenze"
        }
      }
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
