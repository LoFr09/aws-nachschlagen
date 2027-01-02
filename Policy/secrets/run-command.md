# Run Command

**Stichwörter:** ssm, run command, sendcommand, aws-runshellscript, befehl ausführen, Instanz, Darf Befehle auf Servern ausführen (Run Command)

## Wofür

Shell-Befehle auf einer bestimmten Instanz ausführen.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ssm:SendCommand",
      "Resource": [
        "arn:aws:ssm:REGION::document/AWS-RunShellScript",
        "arn:aws:ec2:REGION:KONTO-ID:instance/INSTANZ-ID"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "ssm:GetCommandInvocation",
        "ssm:ListCommandInvocations"
      ],
      "Resource": "*"
    }
  ]
}
```

## Darauf achten

AWS-eigene Dokumente haben kein Konto im ARN (`REGION::document`).

## Beispiel ausgefüllt

Nur `AWS-RunShellScript` auf `i-0123456789abcdef0`.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Instanz `i-0123456789abcdef0`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ssm:SendCommand",
      "Resource": [
        "arn:aws:ssm:eu-central-1::document/AWS-RunShellScript",
        "arn:aws:ec2:eu-central-1:111122223333:instance/i-0123456789abcdef0"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "ssm:GetCommandInvocation",
        "ssm:ListCommandInvocations"
      ],
      "Resource": "*"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
