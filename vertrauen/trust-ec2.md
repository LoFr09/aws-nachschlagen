# Trust Policy: EC2

**Stichwörter:** trust, assume role, ec2, instance profile, instanzprofil

## Wofür

Rolle, die eine EC2-Instanz übernehmen darf.

## JSON / Code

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

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
