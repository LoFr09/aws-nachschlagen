# Benutzer darf ohne SSH auf den Server

**Stichwörter:** ssm, session manager, startsession, terminatesession, benutzer, konsole verbinden

## Wofür

Ein Benutzer darf Sessions zu einer Instanz öffnen und nur seine eigenen beenden.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ssm:StartSession",
      "Resource": [
        "arn:aws:ec2:REGION:KONTO-ID:instance/INSTANZ-ID",
        "arn:aws:ssm:REGION:KONTO-ID:document/SSM-SessionManagerRunShell"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "ssm:TerminateSession",
        "ssm:ResumeSession"
      ],
      "Resource": "arn:aws:ssm:*:*:session/${aws:username}-*"
    }
  ]
}
```

## Darauf achten

Die Instanz selbst braucht `AmazonSSMManagedInstanceCore` (siehe `Policy/ec2/server-ist-ohne-ssh-erreichbar-session-manager.md`).

## Beispiel ausgefüllt

Nur zu `i-0123456789abcdef0`.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Instanz `i-0123456789abcdef0`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ssm:StartSession",
      "Resource": [
        "arn:aws:ec2:eu-central-1:111122223333:instance/i-0123456789abcdef0",
        "arn:aws:ssm:eu-central-1:111122223333:document/SSM-SessionManagerRunShell"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "ssm:TerminateSession",
        "ssm:ResumeSession"
      ],
      "Resource": "arn:aws:ssm:*:*:session/${aws:username}-*"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
