# RDS Überwachung

**Stichwörter:** trust, assume role, vertrauen, rds, enhanced monitoring, Policy, Rolle für Datenbank-Überwachung (RDS)

## Wofür

Rolle, die RDS Enhanced Monitoring übernehmen darf.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "monitoring.rds.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

## Darauf achten

Dazu verwaltete Policy `AmazonRDSEnhancedMonitoringRole`.

## Beispiel

Die Rolle darf nur von `monitoring.rds.amazonaws.com` übernommen werden.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
