# AWS Policys

**Stichwörter:** managed policy, verwaltete policy, AdministratorAccess, ReadOnlyAccess, PowerUserAccess, schnell, Wichtige, AWS-Policys, Fertige Policys von AWS

## Wofür

Fertige Policys von AWS, wenn least privilege nicht verlangt ist.

## Vorlage

| Policy | Wofür |
|---|---|
| `AdministratorAccess` | alles |
| `PowerUserAccess` | alles ausser IAM und Organizations |
| `ReadOnlyAccess` | alles lesen |
| `AWSLambdaBasicExecutionRole` | Lambda: Logs |
| `AWSLambdaVPCAccessExecutionRole` | Lambda in VPC |
| `AWSLambdaSQSQueueExecutionRole` | Lambda mit SQS-Trigger |
| `AWSLambdaDynamoDBExecutionRole` | Lambda mit DynamoDB-Stream |
| `AmazonSSMManagedInstanceCore` | EC2 mit Session Manager |
| `CloudWatchAgentServerPolicy` | CloudWatch Agent auf EC2 |
| `AmazonECSTaskExecutionRolePolicy` | ECS Execution Role |
| `AmazonEC2ReadOnlyAccess` | EC2 lesen |
| `AmazonS3ReadOnlyAccess` | S3 lesen (alle Buckets) |
| `AmazonRDSEnhancedMonitoringRole` | RDS Enhanced Monitoring |
| `AmazonAPIGatewayPushToCloudWatchLogs` | API Gateway Logs |
| `AWSXRayDaemonWriteAccess` | X-Ray Traces schreiben |

## Darauf achten

Wenn die Aufgabe «nur …» oder «nichts darüber hinaus» sagt, keine verwaltete Policy mit `*`-Rechten nehmen.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
