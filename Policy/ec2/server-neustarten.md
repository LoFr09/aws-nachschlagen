# Server neustarten

**Stichwörter:** ec2, rebootinstances, eine instanz, instance id, Darf nur einen bestimmten Server neu starten

## Wofür

Nur eine bestimmte Instanz darf neu gestartet werden.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:RebootInstances",
        "ec2:StartInstances",
        "ec2:StopInstances"
      ],
      "Resource": "arn:aws:ec2:REGION:KONTO-ID:instance/INSTANZ-ID"
    },
    {
      "Effect": "Allow",
      "Action": "ec2:DescribeInstances",
      "Resource": "*"
    }
  ]
}
```

## Beispiel ausgefüllt

Nur `i-0123456789abcdef0`, keine andere Instanz.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Instanz `i-0123456789abcdef0`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:RebootInstances",
        "ec2:StartInstances",
        "ec2:StopInstances"
      ],
      "Resource": "arn:aws:ec2:eu-central-1:111122223333:instance/i-0123456789abcdef0"
    },
    {
      "Effect": "Allow",
      "Action": "ec2:DescribeInstances",
      "Resource": "*"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
