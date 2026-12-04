# Lambda: in einer VPC laufen

**Stichwörter:** lambda, vpc, subnetz, eni, netzwerkschnittstelle, AWSLambdaVPCAccessExecutionRole, private

## Wofür

Funktion soll in privaten Subnetzen laufen (z. B. für RDS).

## JSON / Code

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "LogGroupAnlegen",
      "Effect": "Allow",
      "Action": "logs:CreateLogGroup",
      "Resource": "arn:aws:logs:REGION:KONTO-ID:*"
    },
    {
      "Sid": "LogsSchreiben",
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:REGION:KONTO-ID:log-group:/aws/lambda/FUNKTION:*"
    },
    {
      "Sid": "ENI",
      "Effect": "Allow",
      "Action": [
        "ec2:CreateNetworkInterface",
        "ec2:DescribeNetworkInterfaces",
        "ec2:DeleteNetworkInterface"
      ],
      "Resource": "*"
    }
  ]
}
```

## Darauf achten

Am schnellsten: verwaltete Policy `AWSLambdaVPCAccessExecutionRole` anhängen. Ohne NAT Gateway oder VPC Endpoint hat die Funktion in der VPC kein Internet.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
