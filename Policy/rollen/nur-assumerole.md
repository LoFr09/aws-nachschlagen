# Nur AssumeRole

**Stichwörter:** trust, assume role, principal rolle, rollenkette, role chaining, Policy, Rolle die nur eine andere Rolle benutzen darf

## Wofür

Nicht das ganze Konto, sondern genau eine andere Rolle darf diese Rolle übernehmen.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::KONTO-ID:role/ROLLE"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

## Darauf achten

Die Rolle im Principal muss existieren, sonst lehnt IAM die Trust Policy ab.

## Beispiel ausgefüllt

Nur die Rolle `lambda-report-rolle` darf diese Rolle übernehmen.

Eingesetzt: Konto `111122223333`, Rolle `lambda-report-rolle`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111122223333:role/lambda-report-rolle"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
