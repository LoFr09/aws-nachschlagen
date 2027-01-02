# Firewall ändern

**Stichwörter:** ec2, security group, authorizesecuritygroupingress, ec2:vpc, regeln ändern, Groups, Darf Firewalls nur in einem Netz ändern

## Wofür

Regeln nur an Security Groups einer bestimmten VPC ändern.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:AuthorizeSecurityGroupIngress",
        "ec2:RevokeSecurityGroupIngress",
        "ec2:AuthorizeSecurityGroupEgress",
        "ec2:RevokeSecurityGroupEgress"
      ],
      "Resource": "arn:aws:ec2:REGION:KONTO-ID:security-group/*",
      "Condition": {
        "ArnEquals": {
          "ec2:Vpc": "arn:aws:ec2:REGION:KONTO-ID:vpc/VPC-ID"
        }
      }
    },
    {
      "Effect": "Allow",
      "Action": "ec2:DescribeSecurityGroups",
      "Resource": "*"
    }
  ]
}
```

## Beispiel ausgefüllt

Nur Security Groups in `vpc-0a1b2c3d4e5f67890`.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, VPC `vpc-0a1b2c3d4e5f67890`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:AuthorizeSecurityGroupIngress",
        "ec2:RevokeSecurityGroupIngress",
        "ec2:AuthorizeSecurityGroupEgress",
        "ec2:RevokeSecurityGroupEgress"
      ],
      "Resource": "arn:aws:ec2:eu-central-1:111122223333:security-group/*",
      "Condition": {
        "ArnEquals": {
          "ec2:Vpc": "arn:aws:ec2:eu-central-1:111122223333:vpc/vpc-0a1b2c3d4e5f67890"
        }
      }
    },
    {
      "Effect": "Allow",
      "Action": "ec2:DescribeSecurityGroups",
      "Resource": "*"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
