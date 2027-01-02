# IAM Anmeldung

**Stichwörter:** rds, iam authentication, rds-db:connect, datenbank, token, Anmeldung, Darf ohne Passwort an die Datenbank

## Wofür

Erlaubt einem Dienst die Anmeldung als DB-Benutzer per IAM-Token.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "rds-db:connect",
      "Resource": "arn:aws:rds-db:REGION:KONTO-ID:dbuser:DB-RESOURCE-ID/DB-BENUTZER"
    }
  ]
}
```

## Darauf achten

DB-RESOURCE-ID ist die Resource ID der Instanz (beginnt mit `db-`), nicht ihr Name. IAM-Auth muss an der Instanz eingeschaltet sein.

## Beispiel ausgefüllt

Anmeldung nur als `app_user`.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, DB-Resource-ID `db-ABCDEFGHIJKL01234`, DB-Benutzer `app_user`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "rds-db:connect",
      "Resource": "arn:aws:rds-db:eu-central-1:111122223333:dbuser:db-ABCDEFGHIJKL01234/app_user"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
