# Index

Mit Ctrl+F nach einem Stichwort suchen. Platzhalter in den Mustern: `KONTO-ID`, `REGION`, `BUCKET`, `TABELLE`, `FUNKTION` usw. ersetzen.

| Muster | Stichwörter |
|---|---|
| [CloudWatch: eigene Metriken schreiben](cloudwatch/cloudwatch-metriken-schreiben.md) | cloudwatch, putmetricdata, metrik, monitoring, agent, CloudWatchAgentServerPolicy |
| [CodeBuild: Logs, Artefakte, ECR-Push](codebuild/codebuild-grundrechte.md) | codebuild, build, logs, artefakte, s3, ecr, docker |
| [DynamoDB: nur lesen](dynamodb/dynamodb-nur-lesen.md) | dynamodb, lesen, getitem, query, scan, read only |
| [EC2: Zugriff über Session Manager statt SSH](ec2/ec2-ssm-session-manager.md) | ec2, ssm, session manager, kein ssh, port 22 zu, AmazonSSMManagedInstanceCore |
| [EC2: nur getaggte Instanzen starten und stoppen](ec2/ec2-start-stop-nach-tag.md) | ec2, start, stop, tag, condition, resourcetag |
| [ECR: Image pushen](ecr/ecr-push.md) | ecr, docker push, image hochladen, repository, codebuild |
| [ECS: Task Execution Role](ecs/ecs-task-execution-role.md) | ecs, fargate, execution role, ecr pull, image ziehen, logs, AmazonECSTaskExecutionRolePolicy |
| [IAM: Rolle an einen Dienst übergeben (PassRole)](iam/iam-passrole.md) | iam, passrole, rolle zuweisen, lambda erstellen, accessdenied passrole |
| [IAM: eigenen Benutzer ansehen](iam/iam-user-sich-selbst.md) | iam, getuser, eigener user, aws:username, variable |
| [Lambda: DynamoDB lesen und schreiben](lambda/lambda-dynamodb.md) | lambda, dynamodb, putitem, getitem, updateitem, query, tabelle |
| [Lambda: Logs schreiben (Grundrechte)](lambda/lambda-logs.md) | lambda, logs, cloudwatch logs, log group, basic execution, AWSLambdaBasicExecutionRole |
| [Lambda: in S3 schreiben (Sprint 2 komplett)](lambda/lambda-s3-schreiben.md) | lambda, s3, putobject, reports, sprint 2, ausführungsrolle |
| [Lambda: Secret lesen](lambda/lambda-secrets.md) | lambda, secrets manager, getsecretvalue, passwort, datenbank zugang |
| [Lambda: in einer VPC laufen](lambda/lambda-vpc.md) | lambda, vpc, subnetz, eni, netzwerkschnittstelle, AWSLambdaVPCAccessExecutionRole, private |
| [Lambda-Code (Python): Eintrag in DynamoDB](lambda/python-dynamodb-put.md) | python, boto3, dynamodb, put_item, lambda code |
| [Lambda-Code (Python): Datei in S3 ablegen](lambda/python-s3-put.md) | python, boto3, put_object, lambda code, handler, s3 schreiben, sprint 2 |
| [RDS: Anmeldung mit IAM statt Passwort](rds/rds-iam-auth.md) | rds, iam authentication, rds-db:connect, datenbank, token |
| [Route 53: DNS-Einträge einer Zone ändern](route53/route53-eintraege-aendern.md) | route53, dns, record, changeresourcerecordsets, hosted zone |
| [S3 Bucket Policy: Zugriff nur über CloudFront (OAC)](s3/s3-bucket-policy-cloudfront-oac.md) | s3, cloudfront, oac, origin access control, statische webseite, privat |
| [S3 Bucket Policy: nur HTTPS](s3/s3-bucket-policy-nur-https.md) | s3, bucket policy, https, tls, securetransport, verschlüsselung in transit, deny |
| [S3: Objekte lesen](s3/s3-getobject-lesen.md) | s3, getobject, lesen, download, read |
| [S3: auflisten, lesen, schreiben, löschen](s3/s3-lesen-schreiben-auflisten.md) | s3, listbucket, getobject, putobject, deleteobject, vollzugriff auf einen bucket |
| [S3: nur schreiben unter einem Präfix](s3/s3-putobject-praefix.md) | s3, putobject, schreiben, upload, präfix, prefix, reports, least privilege, sprint 2 |
| [KMS: Schlüssel benutzen](secrets-ssm-kms/kms-key-nutzen.md) | kms, verschlüsseln, entschlüsseln, decrypt, encrypt, generatedatakey, customer managed key |
| [SSM Parameter Store: Parameter lesen](secrets-ssm-kms/ssm-parameter-lesen.md) | ssm, parameter store, getparameter, konfiguration, securestring |
| [Trust Policy: CodeBuild](vertrauen/trust-codebuild.md) | trust, codebuild, build, pipeline |
| [Trust Policy: CodePipeline](vertrauen/trust-codepipeline.md) | trust, codepipeline, pipeline, ci/cd |
| [Trust Policy: EC2](vertrauen/trust-ec2.md) | trust, assume role, ec2, instance profile, instanzprofil |
| [Trust Policy: ECS Tasks](vertrauen/trust-ecs-tasks.md) | trust, ecs, fargate, task role, task execution role |
| [Trust Policy: Lambda](vertrauen/trust-lambda.md) | trust, assume role, vertrauen, lambda, ausführungsrolle, execution role |
