# Rechte zum Kopieren (Policys)

Mit Ctrl+F nach einem Stichwort suchen. Jedes Muster hat eine **Vorlage** mit Platzhaltern (`KONTO-ID`, `REGION`, `BUCKET` …) und ein **ausgefülltes Beispiel** mit Beispielwerten (Konto `111122223333` ist das Beispielkonto der AWS-Doku).

Zuerst lesen: [ARN](grundlagen/arn.md) · [Policy Aufbau](grundlagen/policy-aufbau.md) · [Bedingungen (Condition)](grundlagen/bedingungen-condition.md)


## Zertifikate (ACM)

| Muster | Stichwörter |
|---|---|
| [Zertifikate holen](acm/zertifikate-holen.md) | acm, zertifikat, certificate, https, tls, requestcertificate |

## CloudFront

| Muster | Stichwörter |
|---|---|
| [Cache leeren](cloudfront/cache-leeren.md) | cloudfront, invalidation, cache leeren, createinvalidation, deploy |

## Logs und Alarme (CloudWatch)

| Muster | Stichwörter |
|---|---|
| [Alarme erstellen](cloudwatch/alarme-erstellen.md) | cloudwatch, alarm, putmetricalarm, überwachung, sns |
| [Metriken senden](cloudwatch/metriken-senden.md) | cloudwatch, putmetricdata, metrik, monitoring, agent, CloudWatchAgentServerPolicy |
| [Logs lesen](cloudwatch/logs-lesen.md) | logs, lesen, getlogevents, filterlogevents, log group, fehlersuche |
| [Logs Dauer](cloudwatch/logs-dauer.md) | logs, retention, aufbewahrung, putretentionpolicy |

## CodeBuild und CodePipeline

| Muster | Stichwörter |
|---|---|
| [CodeBuild Rechte](codebuild/codebuild-rechte.md) | codebuild, build, logs, artefakte, s3, ecr, docker |
| [Pipeline Rechte](codebuild/pipeline-rechte.md) | codepipeline, codebuild, startbuild, batchgetbuilds, artefakte |

## Tabellen (DynamoDB)

| Muster | Stichwörter |
|---|---|
| [Tabelle sichern](dynamodb/tabelle-sichern.md) | dynamodb, backup, createbackup, sicherung |
| [Eigene Einträge](dynamodb/eigene-eintraege.md) | dynamodb, leadingkeys, fine-grained, eigene einträge, partition key, abac |
| [Tabelle lesen](dynamodb/tabelle-lesen.md) | dynamodb, lesen, getitem, query, scan, read only |
| [Ohne Löschen](dynamodb/ohne-loeschen.md) | dynamodb, deletetable verbieten, deny, schutz |
| [Volle Tabelle](dynamodb/volle-tabelle.md) | dynamodb, dynamodb:*, vollzugriff, eine tabelle |

## Server (EC2)

| Muster | Stichwörter |
|---|---|
| [Disk sichern](ec2/disk-sichern.md) | ec2, ebs, snapshot, createsnapshot, volume, backup |
| [Server neustarten](ec2/server-neustarten.md) | ec2, rebootinstances, eine instanz, instance id |
| [Instance Connect](ec2/instance-connect.md) | ec2, instance connect, ssh, sendsshpublickey, ec2:osuser |
| [Kleine Server](ec2/kleine-server.md) | ec2, runinstances, instanztyp, t3.micro, kosten begrenzen, ec2:instancetype |
| [Server ansehen](ec2/server-ansehen.md) | ec2, read only, describe, nur lesen, AmazonEC2ReadOnlyAccess |
| [S3 lesen](ec2/s3-lesen.md) | ec2, instance profile, s3, getobject, user data, aws s3 cp |
| [Firewall ändern](ec2/firewall-aendern.md) | ec2, security group, authorizesecuritygroupingress, ec2:vpc, regeln ändern |
| [Session Server](ec2/session-server.md) | ec2, ssm, session manager, kein ssh, port 22 zu, AmazonSSMManagedInstanceCore |
| [Tag Pflicht](ec2/tag-pflicht.md) | ec2, start, stop, tag, condition, resourcetag, abac |
| [Session Benutzer](ec2/session-benutzer.md) | ssm, session manager, startsession, terminatesession, benutzer, konsole verbinden |

## Images (ECR)

| Muster | Stichwörter |
|---|---|
| [Images löschen](ecr/images-loeschen.md) | ecr, lifecycle policy, untagged, images aufräumen, expire |
| [Images holen](ecr/images-holen.md) | ecr, pull, docker pull, image herunterladen |
| [Images hochladen](ecr/images-hochladen.md) | ecr, docker push, image hochladen, repository, codebuild |
| [Anderes Konto](ecr/anderes-konto.md) | ecr, repository policy, cross account, anderes konto, pull |

## Container (ECS)

| Muster | Stichwörter |
|---|---|
| [Container öffnen](ecs/container-oeffnen.md) | ecs exec, execute-command, ssmmessages, shell, container debuggen |
| [Passwort lesen](ecs/passwort-lesen.md) | ecs, secrets, task definition, valuefrom, secretsmanager, ssm, umgebungsvariable |
| [Version veröffentlichen](ecs/version-veroeffentlichen.md) | ecs, updateservice, registertaskdefinition, deploy, codepipeline, passrole |
| [Execution Role](ecs/execution-role.md) | ecs, fargate, execution role, ecr pull, image ziehen, logs, AmazonECSTaskExecutionRolePolicy |
| [Task Role](ecs/task-role.md) | ecs, task role, container, s3, anwendung |

## Zuerst lesen: Grundlagen

| Muster | Stichwörter |
|---|---|
| [ARN](grundlagen/arn.md) | arn, aufbau, format, resource, ressource, doppelpunkt, :::, konto, region |
| [Bedingungen (Condition)](grundlagen/bedingungen-condition.md) | condition, bedingung, stringequals, stringlike, arnlike, arnequals, ipaddress, bool, numeric, date, ifexists, forallvalues, foranyvalue |
| [Policy Aufbau](grundlagen/policy-aufbau.md) | policy, aufbau, effect, action, resource, condition, principal, sid, version, deny, allow, notaction |
| [AWS Rollen](grundlagen/aws-rollen.md) | service-linked role, auto scaling, elb, load balancer, ecs, rds, AWSServiceRoleFor |
| [AWS Policys](grundlagen/aws-policys.md) | managed policy, verwaltete policy, AdministratorAccess, ReadOnlyAccess, PowerUserAccess, schnell |

## Benutzer und allgemeine Regeln (IAM)

| Muster | Stichwörter |
|---|---|
| [Nur Tag](iam/nur-tag.md) | abac, tags, aws:principaltag, aws:resourcetag, team, projekt |
| [Ohne Benutzerverwaltung](iam/ohne-benutzerverwaltung.md) | poweruser, alles ausser iam, notaction, PowerUserAccess |
| [Eigene Keys](iam/eigene-keys.md) | iam, access key, createaccesskey, rotieren, eigene schlüssel |
| [Eigenes Passwort](iam/eigenes-passwort.md) | iam, changepassword, passwort ändern, password policy |
| [PassRole](iam/passrole.md) | iam, passrole, rolle zuweisen, lambda erstellen, accessdenied passrole, iam:passedtoservice |
| [Sich ansehen](iam/sich-ansehen.md) | iam, getuser, eigener user, aws:username, variable |
| [Nur Region](iam/nur-region.md) | aws:requestedregion, region sperren, deny, region einschränken |
| [Nur MFA](iam/nur-mfa.md) | mfa, aws:multifactorauthpresent, multifaktor, deny ohne mfa |
| [Nur IP](iam/nur-ip.md) | aws:sourceip, ip, firmennetz, notipaddress, deny |
| [Rollen Obergrenze](iam/rollen-obergrenze.md) | iam, permission boundary, createrole, iam:permissionsboundary, delegieren |
| [AssumeRole](iam/assumerole.md) | sts, assumerole, rolle wechseln, switch role, cross account |

## Funktionen (Lambda)

| Muster | Stichwörter |
|---|---|
| [Lambda startet](lambda/lambda-startet.md) | lambda, invokefunction, funktion ruft funktion, verkettet |
| [API startet](lambda/api-startet.md) | lambda, api gateway, rest api, http api, invokefunction, execute-api |
| [EventBridge startet](lambda/eventbridge-startet.md) | lambda, eventbridge, zeitplan, schedule, cron, invokefunction, resource policy |
| [S3 startet](lambda/s3-startet.md) | lambda, resource policy, add-permission, s3 trigger, invokefunction, aws:sourcearn, sourceaccount |
| [Benutzer startet](lambda/benutzer-startet.md) | lambda, invokefunction, aufrufen, invoke, benutzer |
| [Code ändern](lambda/code-aendern.md) | lambda, updatefunctioncode, deploy, codebuild, pipeline, cicd |
| [DynamoDB Zugriff](lambda/dynamodb-zugriff.md) | lambda, dynamodb, putitem, getitem, updateitem, query, tabelle |
| [DynamoDB Stream](lambda/dynamodb-stream.md) | lambda, dynamodb streams, trigger, getrecords, getsharditerator, AWSLambdaDynamoDBExecutionRole |
| [Logs schreiben](lambda/logs-schreiben.md) | lambda, logs, cloudwatch logs, log group, basic execution, AWSLambdaBasicExecutionRole |
| [S3 lesen](lambda/s3-lesen.md) | lambda, s3, getobject, lesen, trigger, datei verarbeiten |
| [S3 speichern](lambda/s3-speichern.md) | lambda, s3, putobject, reports, ausführungsrolle |
| [Passwort wechseln](lambda/passwort-wechseln.md) | lambda, secrets manager, rotation, putsecretvalue, updatesecretversionstage |
| [Passwort lesen](lambda/passwort-lesen.md) | lambda, secrets manager, getsecretvalue, passwort, datenbank zugang |
| [SNS senden](lambda/sns-senden.md) | lambda, sns, publish, mail senden, benachrichtigung |
| [SQS lesen](lambda/sqs-lesen.md) | lambda, sqs, trigger, event source mapping, receivemessage, AWSLambdaSQSQueueExecutionRole |
| [Privates Netz](lambda/privates-netz.md) | lambda, vpc, subnetz, eni, netzwerkschnittstelle, AWSLambdaVPCAccessExecutionRole, private |
| [X-Ray](lambda/x-ray.md) | lambda, x-ray, tracing, puttracesegments, AWSXRayDaemonWriteAccess |
| [Code: API Antwort](lambda/code/api-antwort.md) | python, api gateway, function url, http, json antwort, statuscode, headers |
| [Code: DynamoDB lesen](lambda/code/dynamodb-lesen.md) | python, boto3, dynamodb, get_item, lambda code, lesen |
| [Code: DynamoDB speichern](lambda/code/dynamodb-speichern.md) | python, boto3, dynamodb, put_item, lambda code |
| [Code: S3 lesen](lambda/code/s3-lesen.md) | python, boto3, get_object, s3 event, trigger, records, lambda code |
| [Code: S3 speichern](lambda/code/s3-speichern.md) | python, boto3, put_object, lambda code, handler, s3 schreiben |
| [Code: Passwort lesen](lambda/code/passwort-lesen.md) | python, boto3, secretsmanager, get_secret_value, json, lambda code |
| [Code: SNS senden](lambda/code/sns-senden.md) | python, boto3, sns, publish, lambda code |
| [Code: SQS verarbeiten](lambda/code/sqs-verarbeiten.md) | python, sqs, records, body, lambda code, queue |

## Datenbank (RDS)

| Muster | Stichwörter |
|---|---|
| [IAM Anmeldung](rds/iam-anmeldung.md) | rds, iam authentication, rds-db:connect, datenbank, token |
| [Datenbank sichern](rds/datenbank-sichern.md) | rds, snapshot, backup, createdbsnapshot |
| [Datenbank starten](rds/datenbank-starten.md) | rds, startdbinstance, stopdbinstance, kosten sparen |

## DNS (Route 53)

| Muster | Stichwörter |
|---|---|
| [DNS ändern](route53/dns-aendern.md) | route53, dns, record, changeresourcerecordsets, hosted zone |

## Dateien (S3)

| Muster | Stichwörter |
|---|---|
| [Bucket Einstellungen](s3/bucket-einstellungen.md) | s3, versioning, lifecycle, verschlüsselung einstellen, putbucketversioning, putencryptionconfiguration, bucket policy setzen |
| [Anderes Konto](s3/anderes-konto.md) | s3, cross account, anderes konto, bucket policy, principal aws |
| [CloudFront lesen](s3/cloudfront-lesen.md) | s3, cloudfront, oac, origin access control, statische webseite, privat, aws:sourcearn |
| [CloudTrail speichern](s3/cloudtrail-speichern.md) | s3, cloudtrail, trail, audit, bucket policy, bucket-owner-full-control |
| [CloudWatch speichern](s3/cloudwatch-speichern.md) | s3, cloudwatch logs, export, createexporttask, bucket policy |
| [Nur HTTPS](s3/nur-https.md) | s3, bucket policy, https, tls, securetransport, verschlüsselung in transit, deny |
| [Nur Netz](s3/nur-netz.md) | s3, vpc endpoint, gateway endpoint, aws:sourcevpce, privat, deny |
| [Öffentlich lesen](s3/oeffentlich-lesen.md) | s3, public, öffentlich, static website hosting, principal *, getobject |
| [Eine Datei](s3/eine-datei.md) | s3, getobject, einzelne datei, genau ein objekt, config, key |
| [Dateien lesen](s3/dateien-lesen.md) | s3, getobject, lesen, download, read |
| [Dateien bearbeiten](s3/dateien-bearbeiten.md) | s3, listbucket, getobject, putobject, deleteobject, vollzugriff auf einen bucket |
| [Lifecycle](s3/lifecycle.md) | s3, lifecycle, ablaufen, löschen nach tagen, glacier, transition, expiration |
| [Löschen verbieten](s3/loeschen-verbieten.md) | s3, deleteobject, löschen verbieten, deny, schutz |
| [Dateien auflisten](s3/dateien-auflisten.md) | s3, read only, nur lesen, listbucket, getobject, auflisten |
| [Nur verschlüsselt](s3/nur-verschluesselt.md) | s3, verschlüsselung, sse-kms, server-side-encryption, deny, putobject, kms |
| [Eigener Ordner](s3/eigener-ordner.md) | s3, home ordner, aws:username, s3:prefix, listbucket, pro benutzer, variable |
| [Ein Ordner](s3/ein-ordner.md) | s3, putobject, schreiben, upload, präfix, prefix, ordner, reports, least privilege |
| [Replikation](s3/replikation.md) | s3, replikation, replication, crr, srr, kopie, zweiter bucket |

## Passwörter, Werte und Schlüssel (Secrets Manager, SSM, KMS)

| Muster | Stichwörter |
|---|---|
| [Schlüssel benutzen](secrets/schluessel-benutzen.md) | kms, verschlüsseln, entschlüsseln, decrypt, encrypt, generatedatakey, customer managed key |
| [Schlüssel AWS](secrets/schluessel-aws.md) | kms, key policy, service principal, cloudwatch logs, kms:viaservice, verschlüsselte logs |
| [Schlüssel Standard](secrets/schluessel-standard.md) | kms, key policy, schlüsselrichtlinie, root, enable iam user permissions |
| [Passwort lesen](secrets/passwort-lesen.md) | secrets manager, getsecretvalue, secret, passwort |
| [Parameter lesen](secrets/parameter-lesen.md) | ssm, parameter store, getparameter, konfiguration, securestring |
| [Run Command](secrets/run-command.md) | ssm, run command, sendcommand, aws-runshellscript, befehl ausführen |

## Nachrichten (SQS, SNS)

| Muster | Stichwörter |
|---|---|
| [EventBridge SNS](sqs-sns/eventbridge-sns.md) | sns, eventbridge, regel, publish, topic policy |
| [S3 SNS](sqs-sns/s3-sns.md) | sns, topic policy, s3 event, publish, benachrichtigung |
| [SNS senden](sqs-sns/sns-senden.md) | sns, publish, benachrichtigung, mail, alarm |
| [S3 SQS](sqs-sns/s3-sqs.md) | sqs, queue policy, s3 event notification, sendmessage, aws:sourcearn |
| [SQS Zugriff](sqs-sns/sqs-zugriff.md) | sqs, sendmessage, receivemessage, deletemessage, queue, warteschlange |

## Rollen: welcher Dienst darf sie benutzen? (Trust Policy)

| Muster | Stichwörter |
|---|---|
| [Anderes Konto](rollen/anderes-konto.md) | trust, cross account, anderes konto, externalid, external id, assume role, drittanbieter |
| [API Gateway](rollen/api-gateway.md) | trust, assume role, vertrauen, api gateway, cloudwatch logs api |
| [CodeBuild](rollen/codebuild.md) | trust, assume role, vertrauen, codebuild, build |
| [CodePipeline](rollen/codepipeline.md) | trust, assume role, vertrauen, codepipeline, pipeline, ci/cd |
| [EC2](rollen/ec2.md) | trust, assume role, vertrauen, ec2, instance profile, instanzprofil |
| [ECS](rollen/ecs.md) | trust, assume role, vertrauen, ecs, fargate, task role, task execution role |
| [Benutzer MFA](rollen/benutzer-mfa.md) | trust, assume role, mfa, admin rolle, eigenes konto, multifactor |
| [EventBridge](rollen/eventbridge.md) | trust, assume role, vertrauen, eventbridge, events, regel, ziel, target |
| [Lambda](rollen/lambda.md) | trust, assume role, vertrauen, lambda, ausführungsrolle, execution role |
| [Lambda Edge](rollen/lambda-edge.md) | trust, lambda@edge, cloudfront, edgelambda |
| [Nur AssumeRole](rollen/nur-assumerole.md) | trust, assume role, principal rolle, rollenkette, role chaining |
| [RDS Überwachung](rollen/rds-ueberwachung.md) | trust, assume role, vertrauen, rds, enhanced monitoring |
| [S3 Replikation](rollen/s3-replikation.md) | trust, assume role, vertrauen, s3, replikation, replication |
| [Step Functions](rollen/step-functions.md) | trust, assume role, vertrauen, step functions, state machine, workflow |
| [Flow Logs](rollen/flow-logs.md) | trust, assume role, vertrauen, vpc, flow logs, netzwerk-logs |

## Netz (VPC)

| Muster | Stichwörter |
|---|---|
| [Flow Logs](vpc/flow-logs.md) | vpc, flow logs, netzwerk-logs, logs, rolle |
| [Endpoint Rechte](vpc/endpoint-rechte.md) | privatelink, interface endpoint, endpoint policy, secrets manager, privat |
| [Ein Bucket](vpc/ein-bucket.md) | vpc endpoint, gateway endpoint, endpoint policy, s3, privat, privatelink |
