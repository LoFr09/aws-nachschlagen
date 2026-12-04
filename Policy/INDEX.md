# Index

Mit Ctrl+F nach einem Stichwort suchen. Jedes Muster hat eine **Vorlage** mit Platzhaltern (`KONTO-ID`, `REGION`, `BUCKET` …) und ein **ausgefülltes Beispiel** mit Beispielwerten (Konto `111122223333` ist das Beispielkonto der AWS-Doku).

Zuerst lesen: [ARN-Aufbau](grundlagen/arn-aufbau.md) · [Aufbau einer Policy](grundlagen/policy-aufbau.md) · [Condition-Operatoren](grundlagen/condition-operatoren.md)


## acm

| Muster | Stichwörter |
|---|---|
| [ACM: Zertifikat anfordern und ansehen](acm/acm-zertifikat.md) | acm, zertifikat, certificate, https, tls, requestcertificate |

## cloudfront

| Muster | Stichwörter |
|---|---|
| [CloudFront: Cache leeren (Invalidation)](cloudfront/cloudfront-invalidation.md) | cloudfront, invalidation, cache leeren, createinvalidation, deploy |

## cloudwatch

| Muster | Stichwörter |
|---|---|
| [CloudWatch: Alarme anlegen](cloudwatch/cloudwatch-alarme.md) | cloudwatch, alarm, putmetricalarm, überwachung, sns |
| [CloudWatch: eigene Metriken schreiben](cloudwatch/cloudwatch-metriken-schreiben.md) | cloudwatch, putmetricdata, metrik, monitoring, agent, CloudWatchAgentServerPolicy |
| [CloudWatch Logs: Logs lesen](cloudwatch/logs-lesen.md) | logs, lesen, getlogevents, filterlogevents, log group, fehlersuche |
| [CloudWatch Logs: Aufbewahrung setzen](cloudwatch/logs-retention-setzen.md) | logs, retention, aufbewahrung, putretentionpolicy |

## codebuild

| Muster | Stichwörter |
|---|---|
| [CodeBuild: Logs, Artefakte, ECR-Push](codebuild/codebuild-grundrechte.md) | codebuild, build, logs, artefakte, s3, ecr, docker |
| [CodePipeline: CodeBuild starten und Artefakte lesen](codebuild/codepipeline-build-starten.md) | codepipeline, codebuild, startbuild, batchgetbuilds, artefakte |

## dynamodb

| Muster | Stichwörter |
|---|---|
| [DynamoDB: Backup erstellen](dynamodb/dynamodb-backup.md) | dynamodb, backup, createbackup, sicherung |
| [DynamoDB: nur eigene Einträge (LeadingKeys)](dynamodb/dynamodb-nur-eigene-eintraege.md) | dynamodb, leadingkeys, fine-grained, eigene einträge, partition key, abac |
| [DynamoDB: nur lesen](dynamodb/dynamodb-nur-lesen.md) | dynamodb, lesen, getitem, query, scan, read only |
| [DynamoDB: schreiben ja, Tabelle löschen nein](dynamodb/dynamodb-ohne-loeschen.md) | dynamodb, deletetable verbieten, deny, schutz |
| [DynamoDB: Vollzugriff auf eine Tabelle](dynamodb/dynamodb-voll-eine-tabelle.md) | dynamodb, dynamodb:*, vollzugriff, eine tabelle |

## ec2

| Muster | Stichwörter |
|---|---|
| [EC2: EBS-Snapshot erstellen](ec2/ec2-ebs-snapshot.md) | ec2, ebs, snapshot, createsnapshot, volume, backup |
| [EC2: genau eine Instanz neu starten](ec2/ec2-eine-instanz.md) | ec2, rebootinstances, eine instanz, instance id |
| [EC2 Instance Connect: SSH-Schlüssel senden](ec2/ec2-instance-connect.md) | ec2, instance connect, ssh, sendsshpublickey, ec2:osuser |
| [EC2: nur bestimmte Instanztypen starten](ec2/ec2-nur-kleine-instanzen.md) | ec2, runinstances, instanztyp, t3.micro, kosten begrenzen, ec2:instancetype |
| [EC2: alles ansehen, nichts ändern](ec2/ec2-nur-lesen.md) | ec2, read only, describe, nur lesen, AmazonEC2ReadOnlyAccess |
| [EC2-Rolle: Instanz liest aus S3](ec2/ec2-rolle-s3-lesen.md) | ec2, instance profile, s3, getobject, user data, aws s3 cp |
| [EC2: Security Groups nur in einer VPC bearbeiten](ec2/ec2-security-groups-in-einer-vpc.md) | ec2, security group, authorizesecuritygroupingress, ec2:vpc, regeln ändern |
| [EC2: Zugriff über Session Manager statt SSH](ec2/ec2-ssm-session-manager.md) | ec2, ssm, session manager, kein ssh, port 22 zu, AmazonSSMManagedInstanceCore |
| [EC2: nur getaggte Instanzen starten und stoppen](ec2/ec2-start-stop-nach-tag.md) | ec2, start, stop, tag, condition, resourcetag, abac |
| [Session Manager: Benutzer darf sich verbinden](ec2/ssm-session-manager-benutzer.md) | ssm, session manager, startsession, terminatesession, benutzer, konsole verbinden |

## ecr

| Muster | Stichwörter |
|---|---|
| [ECR Lifecycle Policy: alte Images löschen](ecr/ecr-lifecycle-policy.md) | ecr, lifecycle policy, untagged, images aufräumen, expire |
| [ECR: Image nur ziehen](ecr/ecr-pull.md) | ecr, pull, docker pull, image herunterladen |
| [ECR: Image pushen](ecr/ecr-push.md) | ecr, docker push, image hochladen, repository, codebuild |
| [ECR Repository Policy: anderes Konto darf ziehen](ecr/ecr-repository-policy-anderes-konto.md) | ecr, repository policy, cross account, anderes konto, pull |

## ecs

| Muster | Stichwörter |
|---|---|
| [ECS Exec: Shell in einen laufenden Container](ecs/ecs-exec.md) | ecs exec, execute-command, ssmmessages, shell, container debuggen |
| [ECS: Secrets in die Task Definition laden](ecs/ecs-execution-role-secrets.md) | ecs, secrets, task definition, valuefrom, secretsmanager, ssm, umgebungsvariable |
| [ECS: neuen Stand ausrollen (Pipeline)](ecs/ecs-service-deployen.md) | ecs, updateservice, registertaskdefinition, deploy, codepipeline, passrole |
| [ECS: Task Execution Role](ecs/ecs-task-execution-role.md) | ecs, fargate, execution role, ecr pull, image ziehen, logs, AmazonECSTaskExecutionRolePolicy |
| [ECS: Task Role, Container liest aus S3](ecs/ecs-task-role-s3.md) | ecs, task role, container, s3, anwendung |

## grundlagen

| Muster | Stichwörter |
|---|---|
| [ARN-Aufbau pro Dienst](grundlagen/arn-aufbau.md) | arn, aufbau, format, resource, ressource, doppelpunkt, :::, konto, region |
| [Condition-Operatoren](grundlagen/condition-operatoren.md) | condition, bedingung, stringequals, stringlike, arnlike, arnequals, ipaddress, bool, numeric, date, ifexists, forallvalues, foranyvalue |
| [Aufbau einer Policy](grundlagen/policy-aufbau.md) | policy, aufbau, effect, action, resource, condition, principal, sid, version, deny, allow, notaction |
| [Service-linked Rollen (legt AWS selbst an)](grundlagen/service-linked-rollen.md) | service-linked role, auto scaling, elb, load balancer, ecs, rds, AWSServiceRoleFor |
| [Wichtige verwaltete AWS-Policys](grundlagen/verwaltete-policys.md) | managed policy, verwaltete policy, AdministratorAccess, ReadOnlyAccess, PowerUserAccess, schnell |

## iam

| Muster | Stichwörter |
|---|---|
| [Alle Dienste: Zugriff nach Tags (ABAC)](iam/abac-tags.md) | abac, tags, aws:principaltag, aws:resourcetag, team, projekt |
| [Alles ausser IAM](iam/admin-ausser-iam.md) | poweruser, alles ausser iam, notaction, PowerUserAccess |
| [IAM: eigene Access Keys verwalten](iam/iam-eigene-zugriffsschluessel.md) | iam, access key, createaccesskey, rotieren, eigene schlüssel |
| [IAM: eigenes Passwort ändern](iam/iam-eigenes-passwort.md) | iam, changepassword, passwort ändern, password policy |
| [IAM: Rolle an einen Dienst übergeben (PassRole)](iam/iam-passrole.md) | iam, passrole, rolle zuweisen, lambda erstellen, accessdenied passrole, iam:passedtoservice |
| [IAM: eigenen Benutzer ansehen](iam/iam-user-sich-selbst.md) | iam, getuser, eigener user, aws:username, variable |
| [Alle Dienste: nur eine Region erlauben](iam/nur-eine-region.md) | aws:requestedregion, region sperren, deny, region einschränken |
| [Alle Dienste: nur mit MFA](iam/nur-mit-mfa.md) | mfa, aws:multifactorauthpresent, multifaktor, deny ohne mfa |
| [Alle Dienste: nur von bestimmten IP-Adressen](iam/nur-von-ip.md) | aws:sourceip, ip, firmennetz, notipaddress, deny |
| [IAM: Rollen nur mit Permission Boundary anlegen](iam/permission-boundary.md) | iam, permission boundary, createrole, iam:permissionsboundary, delegieren |
| [IAM: Rolle übernehmen dürfen (sts:AssumeRole)](iam/rolle-uebernehmen-duerfen.md) | sts, assumerole, rolle wechseln, switch role, cross account |

## lambda

| Muster | Stichwörter |
|---|---|
| [Lambda: andere Funktion aufrufen](lambda/lambda-andere-funktion-aufrufen.md) | lambda, invokefunction, funktion ruft funktion, verkettet |
| [Lambda Resource Policy: API Gateway darf aufrufen](lambda/lambda-aufruf-durch-api-gateway.md) | lambda, api gateway, rest api, http api, invokefunction, execute-api |
| [Lambda Resource Policy: EventBridge-Regel darf aufrufen](lambda/lambda-aufruf-durch-eventbridge.md) | lambda, eventbridge, zeitplan, schedule, cron, invokefunction, resource policy |
| [Lambda Resource Policy: S3 darf die Funktion aufrufen](lambda/lambda-aufruf-durch-s3.md) | lambda, resource policy, add-permission, s3 trigger, invokefunction, aws:sourcearn, sourceaccount |
| [Lambda: Benutzer darf eine Funktion aufrufen](lambda/lambda-aufrufen-duerfen.md) | lambda, invokefunction, aufrufen, invoke, benutzer |
| [Lambda: Code aktualisieren (Deployment)](lambda/lambda-code-deployen.md) | lambda, updatefunctioncode, deploy, codebuild, pipeline, cicd |
| [Lambda: DynamoDB lesen und schreiben](lambda/lambda-dynamodb.md) | lambda, dynamodb, putitem, getitem, updateitem, query, tabelle |
| [Lambda: DynamoDB Stream als Trigger](lambda/lambda-dynamodb-stream.md) | lambda, dynamodb streams, trigger, getrecords, getsharditerator, AWSLambdaDynamoDBExecutionRole |
| [Lambda: Logs schreiben (Grundrechte)](lambda/lambda-logs.md) | lambda, logs, cloudwatch logs, log group, basic execution, AWSLambdaBasicExecutionRole |
| [Lambda: aus S3 lesen](lambda/lambda-s3-lesen.md) | lambda, s3, getobject, lesen, trigger, datei verarbeiten |
| [Lambda: in S3 schreiben (Sprint 2 komplett)](lambda/lambda-s3-schreiben.md) | lambda, s3, putobject, reports, sprint 2, ausführungsrolle |
| [Lambda: Secret rotieren](lambda/lambda-secret-rotation.md) | lambda, secrets manager, rotation, putsecretvalue, updatesecretversionstage |
| [Lambda: Secret lesen](lambda/lambda-secrets.md) | lambda, secrets manager, getsecretvalue, passwort, datenbank zugang |
| [Lambda: Meldung über SNS senden](lambda/lambda-sns-senden.md) | lambda, sns, publish, mail senden, benachrichtigung |
| [Lambda: SQS als Trigger](lambda/lambda-sqs-trigger.md) | lambda, sqs, trigger, event source mapping, receivemessage, AWSLambdaSQSQueueExecutionRole |
| [Lambda: in einer VPC laufen](lambda/lambda-vpc.md) | lambda, vpc, subnetz, eni, netzwerkschnittstelle, AWSLambdaVPCAccessExecutionRole, private |
| [Lambda: X-Ray Tracing](lambda/lambda-xray.md) | lambda, x-ray, tracing, puttracesegments, AWSXRayDaemonWriteAccess |
| [Lambda-Code (Python): Antwort für API Gateway / Function URL](lambda/python-api-antwort.md) | python, api gateway, function url, http, json antwort, statuscode, headers |
| [Lambda-Code (Python): Eintrag aus DynamoDB lesen](lambda/python-dynamodb-get.md) | python, boto3, dynamodb, get_item, lambda code, lesen |
| [Lambda-Code (Python): Eintrag in DynamoDB](lambda/python-dynamodb-put.md) | python, boto3, dynamodb, put_item, lambda code |
| [Lambda-Code (Python): Datei aus S3 lesen (S3-Trigger)](lambda/python-s3-get.md) | python, boto3, get_object, s3 event, trigger, records, lambda code |
| [Lambda-Code (Python): Datei in S3 ablegen](lambda/python-s3-put.md) | python, boto3, put_object, lambda code, handler, s3 schreiben, sprint 2 |
| [Lambda-Code (Python): Secret lesen](lambda/python-secret-lesen.md) | python, boto3, secretsmanager, get_secret_value, json, lambda code |
| [Lambda-Code (Python): Meldung an SNS](lambda/python-sns-senden.md) | python, boto3, sns, publish, lambda code |
| [Lambda-Code (Python): SQS-Nachrichten verarbeiten](lambda/python-sqs-verarbeiten.md) | python, sqs, records, body, lambda code, queue |

## rds

| Muster | Stichwörter |
|---|---|
| [RDS: Anmeldung mit IAM statt Passwort](rds/rds-iam-auth.md) | rds, iam authentication, rds-db:connect, datenbank, token |
| [RDS: Snapshot erstellen](rds/rds-snapshot.md) | rds, snapshot, backup, createdbsnapshot |
| [RDS: Instanz starten und stoppen](rds/rds-start-stop.md) | rds, startdbinstance, stopdbinstance, kosten sparen |

## route53

| Muster | Stichwörter |
|---|---|
| [Route 53: DNS-Einträge einer Zone ändern](route53/route53-eintraege-aendern.md) | route53, dns, record, changeresourcerecordsets, hosted zone |

## s3

| Muster | Stichwörter |
|---|---|
| [S3: Bucket-Einstellungen verwalten](s3/s3-bucket-einstellungen-verwalten.md) | s3, versioning, lifecycle, verschlüsselung einstellen, putbucketversioning, putencryptionconfiguration, bucket policy setzen |
| [S3 Bucket Policy: anderes Konto darf lesen](s3/s3-bucket-policy-anderes-konto.md) | s3, cross account, anderes konto, bucket policy, principal aws |
| [S3 Bucket Policy: Zugriff nur über CloudFront (OAC)](s3/s3-bucket-policy-cloudfront-oac.md) | s3, cloudfront, oac, origin access control, statische webseite, privat, aws:sourcearn |
| [S3 Bucket Policy: CloudTrail darf Logs ablegen](s3/s3-bucket-policy-cloudtrail.md) | s3, cloudtrail, trail, audit, bucket policy, bucket-owner-full-control |
| [S3 Bucket Policy: CloudWatch Logs exportieren](s3/s3-bucket-policy-logs-export.md) | s3, cloudwatch logs, export, createexporttask, bucket policy |
| [S3 Bucket Policy: nur HTTPS](s3/s3-bucket-policy-nur-https.md) | s3, bucket policy, https, tls, securetransport, verschlüsselung in transit, deny |
| [S3 Bucket Policy: nur über einen VPC Endpoint](s3/s3-bucket-policy-nur-vpc-endpoint.md) | s3, vpc endpoint, gateway endpoint, aws:sourcevpce, privat, deny |
| [S3 Bucket Policy: öffentlich lesbar (Website-Hosting)](s3/s3-bucket-policy-oeffentlich-lesen.md) | s3, public, öffentlich, static website hosting, principal *, getobject |
| [S3: genau ein Objekt lesen](s3/s3-ein-objekt-lesen.md) | s3, getobject, einzelne datei, genau ein objekt, config, key |
| [S3: Objekte lesen](s3/s3-getobject-lesen.md) | s3, getobject, lesen, download, read |
| [S3: auflisten, lesen, schreiben, löschen](s3/s3-lesen-schreiben-auflisten.md) | s3, listbucket, getobject, putobject, deleteobject, vollzugriff auf einen bucket |
| [S3 Lifecycle-Regel (JSON für die CLI)](s3/s3-lifecycle-regel.md) | s3, lifecycle, ablaufen, löschen nach tagen, glacier, transition, expiration |
| [S3: Löschen verbieten](s3/s3-loeschen-verbieten.md) | s3, deleteobject, löschen verbieten, deny, schutz |
| [S3: Bucket nur lesen (auflisten und herunterladen)](s3/s3-nur-lesen-mit-liste.md) | s3, read only, nur lesen, listbucket, getobject, auflisten |
| [S3 Bucket Policy: Upload nur mit KMS-Verschlüsselung](s3/s3-nur-verschluesselt-hochladen.md) | s3, verschlüsselung, sse-kms, server-side-encryption, deny, putobject, kms |
| [S3: jeder Benutzer nur sein eigener Ordner](s3/s3-ordner-pro-benutzer.md) | s3, home ordner, aws:username, s3:prefix, listbucket, pro benutzer, variable |
| [S3: nur schreiben unter einem Präfix](s3/s3-putobject-praefix.md) | s3, putobject, schreiben, upload, präfix, prefix, ordner, reports, least privilege, sprint 2 |
| [S3: Rolle für Replikation](s3/s3-replikation-rolle.md) | s3, replikation, replication, crr, srr, kopie, zweiter bucket |

## secrets-ssm-kms

| Muster | Stichwörter |
|---|---|
| [KMS: Schlüssel benutzen](secrets-ssm-kms/kms-key-nutzen.md) | kms, verschlüsseln, entschlüsseln, decrypt, encrypt, generatedatakey, customer managed key |
| [KMS Key Policy: Dienst darf den Key nutzen](secrets-ssm-kms/kms-key-policy-dienst.md) | kms, key policy, service principal, cloudwatch logs, kms:viaservice, verschlüsselte logs |
| [KMS Key Policy: Standard (IAM darf entscheiden)](secrets-ssm-kms/kms-key-policy-standard.md) | kms, key policy, schlüsselrichtlinie, root, enable iam user permissions |
| [Secrets Manager: ein Secret lesen](secrets-ssm-kms/secret-lesen.md) | secrets manager, getsecretvalue, secret, passwort |
| [SSM Parameter Store: Parameter lesen](secrets-ssm-kms/ssm-parameter-lesen.md) | ssm, parameter store, getparameter, konfiguration, securestring |
| [SSM Run Command: Befehl auf einer Instanz ausführen](secrets-ssm-kms/ssm-run-command.md) | ssm, run command, sendcommand, aws-runshellscript, befehl ausführen |

## sqs-sns

| Muster | Stichwörter |
|---|---|
| [SNS Topic Policy: EventBridge darf veröffentlichen](sqs-sns/sns-topic-policy-eventbridge.md) | sns, eventbridge, regel, publish, topic policy |
| [SNS Topic Policy: S3 darf veröffentlichen](sqs-sns/sns-topic-policy-s3.md) | sns, topic policy, s3 event, publish, benachrichtigung |
| [SNS: an ein Topic senden](sqs-sns/sns-veroeffentlichen.md) | sns, publish, benachrichtigung, mail, alarm |
| [SQS Queue Policy: S3 darf Nachrichten senden](sqs-sns/sqs-queue-policy-s3.md) | sqs, queue policy, s3 event notification, sendmessage, aws:sourcearn |
| [SQS: Nachrichten senden und abholen](sqs-sns/sqs-senden-empfangen.md) | sqs, sendmessage, receivemessage, deletemessage, queue, warteschlange |

## vertrauen

| Muster | Stichwörter |
|---|---|
| [Trust Policy: anderes Konto mit External ID](vertrauen/trust-anderes-konto-externalid.md) | trust, cross account, anderes konto, externalid, external id, assume role, drittanbieter |
| [Trust Policy: API Gateway](vertrauen/trust-api-gateway.md) | trust, assume role, vertrauen, api gateway, cloudwatch logs api |
| [Trust Policy: CodeBuild](vertrauen/trust-codebuild.md) | trust, assume role, vertrauen, codebuild, build |
| [Trust Policy: CodePipeline](vertrauen/trust-codepipeline.md) | trust, assume role, vertrauen, codepipeline, pipeline, ci/cd |
| [Trust Policy: EC2](vertrauen/trust-ec2.md) | trust, assume role, vertrauen, ec2, instance profile, instanzprofil |
| [Trust Policy: ECS Tasks](vertrauen/trust-ecs-tasks.md) | trust, assume role, vertrauen, ecs, fargate, task role, task execution role |
| [Trust Policy: Benutzer im eigenen Konto, nur mit MFA](vertrauen/trust-eigenes-konto-mit-mfa.md) | trust, assume role, mfa, admin rolle, eigenes konto, multifactor |
| [Trust Policy: EventBridge](vertrauen/trust-eventbridge.md) | trust, assume role, vertrauen, eventbridge, events, regel, ziel, target |
| [Trust Policy: Lambda](vertrauen/trust-lambda.md) | trust, assume role, vertrauen, lambda, ausführungsrolle, execution role |
| [Trust Policy: Lambda@Edge](vertrauen/trust-lambda-edge.md) | trust, lambda@edge, cloudfront, edgelambda |
| [Trust Policy: nur eine bestimmte Rolle darf übernehmen](vertrauen/trust-nur-eine-rolle.md) | trust, assume role, principal rolle, rollenkette, role chaining |
| [Trust Policy: RDS Enhanced Monitoring](vertrauen/trust-rds-enhanced-monitoring.md) | trust, assume role, vertrauen, rds, enhanced monitoring |
| [Trust Policy: S3 (Replikation)](vertrauen/trust-s3-replikation.md) | trust, assume role, vertrauen, s3, replikation, replication |
| [Trust Policy: Step Functions](vertrauen/trust-step-functions.md) | trust, assume role, vertrauen, step functions, state machine, workflow |
| [Trust Policy: VPC Flow Logs](vertrauen/trust-vpc-flow-logs.md) | trust, assume role, vertrauen, vpc, flow logs, netzwerk-logs |

## vpc

| Muster | Stichwörter |
|---|---|
| [VPC Flow Logs: Rolle für CloudWatch Logs](vpc/flow-logs-rolle.md) | vpc, flow logs, netzwerk-logs, logs, rolle |
| [VPC Interface Endpoint Policy (PrivateLink)](vpc/interface-endpoint-policy.md) | privatelink, interface endpoint, endpoint policy, secrets manager, privat |
| [VPC Endpoint Policy: S3 nur für einen Bucket](vpc/s3-gateway-endpoint-policy.md) | vpc endpoint, gateway endpoint, endpoint policy, s3, privat, privatelink |
