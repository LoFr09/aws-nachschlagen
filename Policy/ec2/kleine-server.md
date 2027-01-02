# Kleine Server

**Stichwörter:** ec2, runinstances, instanztyp, t3.micro, kosten begrenzen, ec2:instancetype, Instanztypen, Darf nur kleine Server starten

## Wofür

Neue Instanzen nur als `t3.micro`.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NurT3Micro",
      "Effect": "Allow",
      "Action": "ec2:RunInstances",
      "Resource": "arn:aws:ec2:REGION:KONTO-ID:instance/*",
      "Condition": {
        "StringEquals": {
          "ec2:InstanceType": "t3.micro"
        }
      }
    },
    {
      "Sid": "Zubehoer",
      "Effect": "Allow",
      "Action": "ec2:RunInstances",
      "Resource": [
        "arn:aws:ec2:REGION::image/*",
        "arn:aws:ec2:REGION:KONTO-ID:subnet/*",
        "arn:aws:ec2:REGION:KONTO-ID:network-interface/*",
        "arn:aws:ec2:REGION:KONTO-ID:security-group/*",
        "arn:aws:ec2:REGION:KONTO-ID:volume/*",
        "arn:aws:ec2:REGION:KONTO-ID:key-pair/*"
      ]
    }
  ]
}
```

## Darauf achten

`RunInstances` berührt mehrere Ressourcen (AMI, Subnetz, Volume …), alle brauchen eine Erlaubnis. Die Bedingung gehört nur auf `instance/*`. AMIs haben kein Konto im ARN.

## Beispiel ausgefüllt

`t3.micro` startet, `m5.large` wird abgelehnt.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NurT3Micro",
      "Effect": "Allow",
      "Action": "ec2:RunInstances",
      "Resource": "arn:aws:ec2:eu-central-1:111122223333:instance/*",
      "Condition": {
        "StringEquals": {
          "ec2:InstanceType": "t3.micro"
        }
      }
    },
    {
      "Sid": "Zubehoer",
      "Effect": "Allow",
      "Action": "ec2:RunInstances",
      "Resource": [
        "arn:aws:ec2:eu-central-1::image/*",
        "arn:aws:ec2:eu-central-1:111122223333:subnet/*",
        "arn:aws:ec2:eu-central-1:111122223333:network-interface/*",
        "arn:aws:ec2:eu-central-1:111122223333:security-group/*",
        "arn:aws:ec2:eu-central-1:111122223333:volume/*",
        "arn:aws:ec2:eu-central-1:111122223333:key-pair/*"
      ]
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
