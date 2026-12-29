# Rolle für Netz-Logs (Flow Logs)

**Stichwörter:** trust, assume role, vertrauen, vpc, flow logs, netzwerk-logs, Policy

## Wofür

Rolle, die VPC Flow Logs übernehmen darf.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "vpc-flow-logs.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

## Darauf achten

Berechtigungen dazu: `Policy/vpc/netz-logs-duerfen-gespeichert-werden-flow-logs.md`.

## Beispiel

Die Rolle darf nur von `vpc-flow-logs.amazonaws.com` übernommen werden.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
