# Disk sichern

**Stichwörter:** ec2, ebs, snapshot, createsnapshot, volume, backup, EBS-Snapshot, Darf Festplatten sichern (Snapshot)

## Wofür

Snapshots eines Volumes anlegen.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ec2:CreateSnapshot",
      "Resource": [
        "arn:aws:ec2:REGION:KONTO-ID:volume/VOLUME-ID",
        "arn:aws:ec2:REGION::snapshot/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeSnapshots",
        "ec2:DescribeVolumes"
      ],
      "Resource": "*"
    }
  ]
}
```

## Darauf achten

Snapshot-ARNs haben kein Konto (`REGION::snapshot`).

## Beispiel ausgefüllt

Nur Volume `vol-0123456789abcdef0`.

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, EBS-Volume `vol-0123456789abcdef0`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ec2:CreateSnapshot",
      "Resource": [
        "arn:aws:ec2:eu-central-1:111122223333:volume/vol-0123456789abcdef0",
        "arn:aws:ec2:eu-central-1::snapshot/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeSnapshots",
        "ec2:DescribeVolumes"
      ],
      "Resource": "*"
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
