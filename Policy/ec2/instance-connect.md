# Instance Connect

**Stichwörter:** ec2, instance connect, ssh, sendsshpublickey, ec2:osuser, SSH-Schlüssel, Darf sich mit Instance Connect verbinden

## Wofür

Benutzer darf sich per Instance Connect als `ec2-user` an einer Instanz anmelden.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ec2-instance-connect:SendSSHPublicKey",
      "Resource": "arn:aws:ec2:REGION:KONTO-ID:instance/INSTANZ-ID",
      "Condition": {
        "StringEquals": {
          "ec2:osuser": "ec2-user"
        }
      }
    },
    {
      "Effect": "Allow",
      "Action": "ec2:DescribeInstances",
      "Resource": "*"
    }
  ]
}
```

## Darauf achten

Port 22 muss für den Bereich von Instance Connect offen sein, sonst Session Manager nehmen.

## Beispiel ausgefüllt

Nur `i-0123456789abcdef0`, nur als `ec2-user`.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Instanz `i-0123456789abcdef0`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ec2-instance-connect:SendSSHPublicKey",
      "Resource": "arn:aws:ec2:eu-central-1:111122223333:instance/i-0123456789abcdef0",
      "Condition": {
        "StringEquals": {
          "ec2:osuser": "ec2-user"
        }
      }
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
