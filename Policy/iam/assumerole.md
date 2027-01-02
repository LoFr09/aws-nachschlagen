# AssumeRole

**Stichwörter:** sts, assumerole, rolle wechseln, switch role, cross account, IAM, Darf in eine Rolle wechseln (AssumeRole)

## Wofür

Benutzer darf eine bestimmte Rolle übernehmen.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::ANDERES-KONTO:role/ROLLE"
    }
  ]
}
```

## Darauf achten

Zwei Seiten müssen passen: diese Policy beim Benutzer und die Trust Policy der Rolle.

## Beispiel ausgefüllt

Rolle `lambda-report-rolle` in Konto 444455556666.

Eingesetzt: fremdes Konto `444455556666`, Rolle `lambda-report-rolle`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::444455556666:role/lambda-report-rolle"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
