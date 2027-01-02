# Flow Logs

**Stichwörter:** vpc, flow logs, netzwerk-logs, logs, rolle, CloudWatch, Netz-Logs dürfen gespeichert werden (Flow Logs)

## Wofür

Rechte, mit denen Flow Logs in eine Log Group schreiben.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents",
        "logs:DescribeLogGroups",
        "logs:DescribeLogStreams"
      ],
      "Resource": "*"
    }
  ]
}
```

## Darauf achten

Trust Policy: [Flow Logs](../rollen/flow-logs.md). Ziel S3 statt Logs braucht keine Rolle.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
