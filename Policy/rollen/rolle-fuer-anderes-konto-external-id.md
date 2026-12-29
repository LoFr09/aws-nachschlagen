# Rolle für anderes Konto (External ID)

**Stichwörter:** trust, cross account, anderes konto, externalid, external id, assume role, drittanbieter, Policy

## Wofür

Ein fremdes Konto darf die Rolle übernehmen, aber nur mit vereinbarter External ID.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::ANDERES-KONTO:root"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "sts:ExternalId": "EXTERNE-ID"
        }
      }
    }
  ]
}
```

## Darauf achten

`:root` heisst «das ganze Konto», im fremden Konto muss zusätzlich ein Benutzer `sts:AssumeRole` auf diese Rolle haben (`Policy/iam/darf-in-eine-rolle-wechseln-assumerole.md`).

## Beispiel ausgefüllt

Nur Konto 444455556666 darf die Rolle übernehmen, und nur wenn es die External ID `Firma-2027-xyz` mitschickt.

Eingesetzt: fremdes Konto `444455556666`, External ID `Firma-2027-xyz`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::444455556666:root"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "sts:ExternalId": "Firma-2027-xyz"
        }
      }
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
