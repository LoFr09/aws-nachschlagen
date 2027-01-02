# ARN

**Stichwörter:** arn, aufbau, format, resource, ressource, doppelpunkt, :::, konto, region, ARN-Aufbau, Dienst, Wie ein ARN aussieht

## Wofür

Wie der ARN einer Ressource aussieht, damit `Resource` genau eine Sache trifft.

## Vorlage

Grundform: `arn:aws:DIENST:REGION:KONTO-ID:RESSOURCE`. Globale Dienste lassen Region (und teils Konto) leer.

| Ressource | ARN |
|---|---|
| S3-Bucket | `arn:aws:s3:::BUCKET` |
| S3-Objekte (alle) | `arn:aws:s3:::BUCKET/*` |
| S3-Objekte unter Präfix | `arn:aws:s3:::BUCKET/reports/*` |
| Lambda-Funktion | `arn:aws:lambda:REGION:KONTO-ID:function:FUNKTION` |
| DynamoDB-Tabelle | `arn:aws:dynamodb:REGION:KONTO-ID:table/TABELLE` |
| DynamoDB-Index | `arn:aws:dynamodb:REGION:KONTO-ID:table/TABELLE/index/*` |
| DynamoDB-Stream | `arn:aws:dynamodb:REGION:KONTO-ID:table/TABELLE/stream/*` |
| EC2-Instanz | `arn:aws:ec2:REGION:KONTO-ID:instance/INSTANZ-ID` |
| VPC | `arn:aws:ec2:REGION:KONTO-ID:vpc/VPC-ID` |
| IAM-Rolle | `arn:aws:iam::KONTO-ID:role/ROLLE` |
| IAM-Benutzer | `arn:aws:iam::KONTO-ID:user/NAME` |
| Ganzes Konto (als Principal) | `arn:aws:iam::KONTO-ID:root` |
| Log Group | `arn:aws:logs:REGION:KONTO-ID:log-group:NAME:*` |
| Secret | `arn:aws:secretsmanager:REGION:KONTO-ID:secret:SECRET-NAME-*` |
| SSM-Parameter `/app/db` | `arn:aws:ssm:REGION:KONTO-ID:parameter/app/db` |
| KMS-Key | `arn:aws:kms:REGION:KONTO-ID:key/KEY-ID` |
| ECR-Repository | `arn:aws:ecr:REGION:KONTO-ID:repository/REPO-NAME` |
| ECS-Cluster | `arn:aws:ecs:REGION:KONTO-ID:cluster/CLUSTER` |
| ECS-Service | `arn:aws:ecs:REGION:KONTO-ID:service/CLUSTER/SERVICE` |
| RDS-Instanz | `arn:aws:rds:REGION:KONTO-ID:db:DB-NAME` |
| CloudFront-Distribution | `arn:aws:cloudfront::KONTO-ID:distribution/DISTRIBUTIONS-ID` |
| Route-53-Zone | `arn:aws:route53:::hostedzone/ZONE-ID` |
| CodeBuild-Projekt | `arn:aws:codebuild:REGION:KONTO-ID:project/PROJEKT` |
| ACM-Zertifikat | `arn:aws:acm:REGION:KONTO-ID:certificate/ZERTIFIKAT-ID` |
| EventBridge-Regel | `arn:aws:events:REGION:KONTO-ID:rule/REGEL` |

## Darauf achten

S3 hat weder Region noch Konto im ARN (`:::`). IAM hat keine Region (`iam::`). Den genauen ARN zeigt die Konsole auf der Detailseite der Ressource an, meist mit Kopierknopf.

## Beispiel ausgefüllt

Eingesetzt: Konto `111122223333`, Region `eu-central-1`, Bucket `firma-reports`, Tabelle `Bestellungen`, Funktion `report-schreiber`, Rolle `lambda-report-rolle`, ECR-Repository `webshop`, Distribution `E1A2B3C4D5E6F7`, KMS-Key `1234abcd-12ab-34cd-56ef-1234567890ab`, Secret `prod/db-zugang`, Hosted Zone `Z0123456789ABCDEFGHIJ`, DB-Instanz `webshop-db`, CodeBuild-Projekt `webshop-build`, VPC `vpc-0a1b2c3d4e5f67890`, Cluster `webshop-cluster`, ECS-Service `webshop-api`, EventBridge-Regel `taeglicher-report`, Instanz `i-0123456789abcdef0`, Zertifikat `abcd1234-ab12-cd34-ef56-abcdef123456`.

Grundform: `arn:aws:DIENST:eu-central-1:111122223333:RESSOURCE`. Globale Dienste lassen Region (und teils Konto) leer.

| Ressource | ARN |
|---|---|
| S3-Bucket | `arn:aws:s3:::firma-reports` |
| S3-Objekte (alle) | `arn:aws:s3:::firma-reports/*` |
| S3-Objekte unter Präfix | `arn:aws:s3:::firma-reports/reports/*` |
| Lambda-Funktion | `arn:aws:lambda:eu-central-1:111122223333:function:report-schreiber` |
| DynamoDB-Tabelle | `arn:aws:dynamodb:eu-central-1:111122223333:table/Bestellungen` |
| DynamoDB-Index | `arn:aws:dynamodb:eu-central-1:111122223333:table/Bestellungen/index/*` |
| DynamoDB-Stream | `arn:aws:dynamodb:eu-central-1:111122223333:table/Bestellungen/stream/*` |
| EC2-Instanz | `arn:aws:ec2:eu-central-1:111122223333:instance/i-0123456789abcdef0` |
| VPC | `arn:aws:ec2:eu-central-1:111122223333:vpc/vpc-0a1b2c3d4e5f67890` |
| IAM-Rolle | `arn:aws:iam::111122223333:role/lambda-report-rolle` |
| IAM-Benutzer | `arn:aws:iam::111122223333:user/NAME` |
| Ganzes Konto (als Principal) | `arn:aws:iam::111122223333:root` |
| Log Group | `arn:aws:logs:eu-central-1:111122223333:log-group:NAME:*` |
| Secret | `arn:aws:secretsmanager:eu-central-1:111122223333:secret:prod/db-zugang-*` |
| SSM-Parameter `/app/db` | `arn:aws:ssm:eu-central-1:111122223333:parameter/app/db` |
| KMS-Key | `arn:aws:kms:eu-central-1:111122223333:key/1234abcd-12ab-34cd-56ef-1234567890ab` |
| ECR-Repository | `arn:aws:ecr:eu-central-1:111122223333:repository/webshop` |
| ECS-Cluster | `arn:aws:ecs:eu-central-1:111122223333:cluster/webshop-cluster` |
| ECS-Service | `arn:aws:ecs:eu-central-1:111122223333:service/webshop-cluster/webshop-api` |
| RDS-Instanz | `arn:aws:rds:eu-central-1:111122223333:db:webshop-db` |
| CloudFront-Distribution | `arn:aws:cloudfront::111122223333:distribution/E1A2B3C4D5E6F7` |
| Route-53-Zone | `arn:aws:route53:::hostedzone/Z0123456789ABCDEFGHIJ` |
| CodeBuild-Projekt | `arn:aws:codebuild:eu-central-1:111122223333:project/webshop-build` |
| ACM-Zertifikat | `arn:aws:acm:eu-central-1:111122223333:certificate/abcd1234-ab12-cd34-ef56-abcdef123456` |
| EventBridge-Regel | `arn:aws:events:eu-central-1:111122223333:rule/taeglicher-report` |

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
