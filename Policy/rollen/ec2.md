# EC2

**Stichwörter:** trust, assume role, vertrauen, ec2, instance profile, instanzprofil, Policy, Rolle für Server (EC2)

## Wofür

Rolle, die EC2 übernehmen darf.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

## Darauf achten

Die Instanz bekommt die Rolle über ein Instance Profile. Wer die Rolle in der Konsole für EC2 erstellt, bekommt das Profil automatisch.

## Beispiel

Die Rolle darf nur von `ec2.amazonaws.com` übernommen werden.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
