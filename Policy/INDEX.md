# Rechte zum Kopieren (Policys)

Mit Ctrl+F nach einem Stichwort suchen. Jedes Muster hat eine **Vorlage** mit Platzhaltern (`KONTO-ID`, `REGION`, `BUCKET` …) und ein **ausgefülltes Beispiel** mit Beispielwerten (Konto `111122223333` ist das Beispielkonto der AWS-Doku).

Zuerst lesen: [Wie ein ARN aussieht](grundlagen/wie-ein-arn-aussieht.md) · [Wie eine Policy aussieht](grundlagen/wie-eine-policy-aussieht.md) · [Bedingungen in einer Policy (Condition)](grundlagen/bedingungen-in-einer-policy-condition.md)


## Zertifikate (ACM)

| Muster | Stichwörter |
|---|---|
| [Darf Zertifikate holen und ansehen](acm/darf-zertifikate-holen-und-ansehen.md) | acm, zertifikat, certificate, https, tls, requestcertificate |

## CloudFront

| Muster | Stichwörter |
|---|---|
| [Darf den Cache leeren](cloudfront/darf-den-cache-leeren.md) | cloudfront, invalidation, cache leeren, createinvalidation, deploy |

## Logs und Alarme (CloudWatch)

| Muster | Stichwörter |
|---|---|
| [Darf Alarme erstellen](cloudwatch/darf-alarme-erstellen.md) | cloudwatch, alarm, putmetricalarm, überwachung, sns |
| [Darf eigene Messwerte senden](cloudwatch/darf-eigene-messwerte-senden.md) | cloudwatch, putmetricdata, metrik, monitoring, agent, CloudWatchAgentServerPolicy |
| [Darf Logs lesen](cloudwatch/darf-logs-lesen.md) | logs, lesen, getlogevents, filterlogevents, log group, fehlersuche |
| [Darf festlegen, wie lange Logs bleiben](cloudwatch/darf-festlegen-wie-lange-logs-bleiben.md) | logs, retention, aufbewahrung, putretentionpolicy |

## CodeBuild und CodePipeline

| Muster | Stichwörter |
|---|---|
| [CodeBuild darf bauen und Images hochladen](codebuild/codebuild-darf-bauen-und-images-hochladen.md) | codebuild, build, logs, artefakte, s3, ecr, docker |
| [Pipeline darf CodeBuild starten](codebuild/pipeline-darf-codebuild-starten.md) | codepipeline, codebuild, startbuild, batchgetbuilds, artefakte |

## Tabellen (DynamoDB)

| Muster | Stichwörter |
|---|---|
| [Darf Tabellen sichern](dynamodb/darf-tabellen-sichern.md) | dynamodb, backup, createbackup, sicherung |
| [Jeder sieht nur seine eigenen Einträge (LeadingKeys)](dynamodb/jeder-sieht-nur-seine-eigenen-eintraege-leadingkeys.md) | dynamodb, leadingkeys, fine-grained, eigene einträge, partition key, abac |
| [Darf Tabelle nur lesen](dynamodb/darf-tabelle-nur-lesen.md) | dynamodb, lesen, getitem, query, scan, read only |
| [Darf schreiben, aber Tabelle nicht löschen](dynamodb/darf-schreiben-aber-tabelle-nicht-loeschen.md) | dynamodb, deletetable verbieten, deny, schutz |
| [Darf alles, aber nur in einer Tabelle](dynamodb/darf-alles-aber-nur-in-einer-tabelle.md) | dynamodb, dynamodb:*, vollzugriff, eine tabelle |

## Server (EC2)

| Muster | Stichwörter |
|---|---|
| [Darf Festplatten sichern (Snapshot)](ec2/darf-festplatten-sichern-snapshot.md) | ec2, ebs, snapshot, createsnapshot, volume, backup |
| [Darf nur einen bestimmten Server neu starten](ec2/darf-nur-einen-bestimmten-server-neu-starten.md) | ec2, rebootinstances, eine instanz, instance id |
| [Darf sich mit Instance Connect verbinden](ec2/darf-sich-mit-instance-connect-verbinden.md) | ec2, instance connect, ssh, sendsshpublickey, ec2:osuser |
| [Darf nur kleine Server starten](ec2/darf-nur-kleine-server-starten.md) | ec2, runinstances, instanztyp, t3.micro, kosten begrenzen, ec2:instancetype |
| [Darf Server nur ansehen](ec2/darf-server-nur-ansehen.md) | ec2, read only, describe, nur lesen, AmazonEC2ReadOnlyAccess |
| [Server darf Dateien aus S3 lesen](ec2/server-darf-dateien-aus-s3-lesen.md) | ec2, instance profile, s3, getobject, user data, aws s3 cp |
| [Darf Firewalls nur in einem Netz ändern](ec2/darf-firewalls-nur-in-einem-netz-aendern.md) | ec2, security group, authorizesecuritygroupingress, ec2:vpc, regeln ändern |
| [Server ist ohne SSH erreichbar (Session Manager)](ec2/server-ist-ohne-ssh-erreichbar-session-manager.md) | ec2, ssm, session manager, kein ssh, port 22 zu, AmazonSSMManagedInstanceCore |
| [Darf nur Server mit bestimmtem Tag starten](ec2/darf-nur-server-mit-bestimmtem-tag-starten.md) | ec2, start, stop, tag, condition, resourcetag, abac |
| [Benutzer darf ohne SSH auf den Server](ec2/benutzer-darf-ohne-ssh-auf-den-server.md) | ssm, session manager, startsession, terminatesession, benutzer, konsole verbinden |

## Images (ECR)

| Muster | Stichwörter |
|---|---|
| [Alte Images automatisch löschen](ecr/alte-images-automatisch-loeschen.md) | ecr, lifecycle policy, untagged, images aufräumen, expire |
| [Darf Images holen](ecr/darf-images-holen.md) | ecr, pull, docker pull, image herunterladen |
| [Darf Images hochladen](ecr/darf-images-hochladen.md) | ecr, docker push, image hochladen, repository, codebuild |
| [Anderes Konto darf Images holen](ecr/anderes-konto-darf-images-holen.md) | ecr, repository policy, cross account, anderes konto, pull |

## Container (ECS)

| Muster | Stichwörter |
|---|---|
| [Darf in den Container einsteigen](ecs/darf-in-den-container-einsteigen.md) | ecs exec, execute-command, ssmmessages, shell, container debuggen |
| [Container bekommt Passwörter beim Start](ecs/container-bekommt-passwoerter-beim-start.md) | ecs, secrets, task definition, valuefrom, secretsmanager, ssm, umgebungsvariable |
| [Darf neue Container-Version veröffentlichen](ecs/darf-neue-container-version-veroeffentlichen.md) | ecs, updateservice, registertaskdefinition, deploy, codepipeline, passrole |
| [Container darf starten und Logs schreiben (Execution Role)](ecs/container-darf-starten-und-logs-schreiben-execution-role.md) | ecs, fargate, execution role, ecr pull, image ziehen, logs, AmazonECSTaskExecutionRolePolicy |
| [Container darf Dateien aus S3 lesen (Task Role)](ecs/container-darf-dateien-aus-s3-lesen-task-role.md) | ecs, task role, container, s3, anwendung |

## Zuerst lesen: Grundlagen

| Muster | Stichwörter |
|---|---|
| [Wie ein ARN aussieht](grundlagen/wie-ein-arn-aussieht.md) | arn, aufbau, format, resource, ressource, doppelpunkt, :::, konto, region |
| [Bedingungen in einer Policy (Condition)](grundlagen/bedingungen-in-einer-policy-condition.md) | condition, bedingung, stringequals, stringlike, arnlike, arnequals, ipaddress, bool, numeric, date, ifexists, forallvalues, foranyvalue |
| [Wie eine Policy aussieht](grundlagen/wie-eine-policy-aussieht.md) | policy, aufbau, effect, action, resource, condition, principal, sid, version, deny, allow, notaction |
| [Rollen, die AWS selbst erstellt](grundlagen/rollen-die-aws-selbst-erstellt.md) | service-linked role, auto scaling, elb, load balancer, ecs, rds, AWSServiceRoleFor |
| [Fertige Policys von AWS](grundlagen/fertige-policys-von-aws.md) | managed policy, verwaltete policy, AdministratorAccess, ReadOnlyAccess, PowerUserAccess, schnell |

## Benutzer und allgemeine Regeln (IAM)

| Muster | Stichwörter |
|---|---|
| [Zugriff nur bei passendem Tag](iam/zugriff-nur-bei-passendem-tag.md) | abac, tags, aws:principaltag, aws:resourcetag, team, projekt |
| [Darf alles ausser Benutzer verwalten](iam/darf-alles-ausser-benutzer-verwalten.md) | poweruser, alles ausser iam, notaction, PowerUserAccess |
| [Darf eigene Access Keys verwalten](iam/darf-eigene-access-keys-verwalten.md) | iam, access key, createaccesskey, rotieren, eigene schlüssel |
| [Darf eigenes Passwort ändern](iam/darf-eigenes-passwort-aendern.md) | iam, changepassword, passwort ändern, password policy |
| [Darf eine Rolle weitergeben (PassRole)](iam/darf-eine-rolle-weitergeben-passrole.md) | iam, passrole, rolle zuweisen, lambda erstellen, accessdenied passrole, iam:passedtoservice |
| [Darf sich selbst ansehen](iam/darf-sich-selbst-ansehen.md) | iam, getuser, eigener user, aws:username, variable |
| [Nur in einer Region erlaubt](iam/nur-in-einer-region-erlaubt.md) | aws:requestedregion, region sperren, deny, region einschränken |
| [Nur mit zweitem Faktor erlaubt (MFA)](iam/nur-mit-zweitem-faktor-erlaubt-mfa.md) | mfa, aws:multifactorauthpresent, multifaktor, deny ohne mfa |
| [Nur von bestimmten IP-Adressen erlaubt](iam/nur-von-bestimmten-ip-adressen-erlaubt.md) | aws:sourceip, ip, firmennetz, notipaddress, deny |
| [Darf Rollen nur mit Obergrenze erstellen](iam/darf-rollen-nur-mit-obergrenze-erstellen.md) | iam, permission boundary, createrole, iam:permissionsboundary, delegieren |
| [Darf in eine Rolle wechseln (AssumeRole)](iam/darf-in-eine-rolle-wechseln-assumerole.md) | sts, assumerole, rolle wechseln, switch role, cross account |

## Funktionen (Lambda)

| Muster | Stichwörter |
|---|---|
| [Funktion darf andere Funktion starten](lambda/funktion-darf-andere-funktion-starten.md) | lambda, invokefunction, funktion ruft funktion, verkettet |
| [API darf die Funktion starten](lambda/api-darf-die-funktion-starten.md) | lambda, api gateway, rest api, http api, invokefunction, execute-api |
| [EventBridge darf die Funktion starten](lambda/eventbridge-darf-die-funktion-starten.md) | lambda, eventbridge, zeitplan, schedule, cron, invokefunction, resource policy |
| [S3 darf die Funktion starten](lambda/s3-darf-die-funktion-starten.md) | lambda, resource policy, add-permission, s3 trigger, invokefunction, aws:sourcearn, sourceaccount |
| [Benutzer darf die Funktion starten](lambda/benutzer-darf-die-funktion-starten.md) | lambda, invokefunction, aufrufen, invoke, benutzer |
| [Darf Code der Funktion ändern](lambda/darf-code-der-funktion-aendern.md) | lambda, updatefunctioncode, deploy, codebuild, pipeline, cicd |
| [Funktion darf Tabelle lesen und schreiben](lambda/funktion-darf-tabelle-lesen-und-schreiben.md) | lambda, dynamodb, putitem, getitem, updateitem, query, tabelle |
| [Funktion darf Tabellen-Änderungen lesen (Stream)](lambda/funktion-darf-tabellen-aenderungen-lesen-stream.md) | lambda, dynamodb streams, trigger, getrecords, getsharditerator, AWSLambdaDynamoDBExecutionRole |
| [Funktion darf Logs schreiben](lambda/funktion-darf-logs-schreiben.md) | lambda, logs, cloudwatch logs, log group, basic execution, AWSLambdaBasicExecutionRole |
| [Funktion darf Dateien aus S3 lesen](lambda/funktion-darf-dateien-aus-s3-lesen.md) | lambda, s3, getobject, lesen, trigger, datei verarbeiten |
| [Funktion darf Dateien in S3 speichern](lambda/funktion-darf-dateien-in-s3-speichern.md) | lambda, s3, putobject, reports, ausführungsrolle |
| [Funktion darf Passwort wechseln (Rotation)](lambda/funktion-darf-passwort-wechseln-rotation.md) | lambda, secrets manager, rotation, putsecretvalue, updatesecretversionstage |
| [Funktion darf Passwort lesen (Secret)](lambda/funktion-darf-passwort-lesen-secret.md) | lambda, secrets manager, getsecretvalue, passwort, datenbank zugang |
| [Funktion darf Nachricht schicken (SNS)](lambda/funktion-darf-nachricht-schicken-sns.md) | lambda, sns, publish, mail senden, benachrichtigung |
| [Funktion darf Queue lesen (SQS)](lambda/funktion-darf-queue-lesen-sqs.md) | lambda, sqs, trigger, event source mapping, receivemessage, AWSLambdaSQSQueueExecutionRole |
| [Funktion darf ins private Netz (VPC)](lambda/funktion-darf-ins-private-netz-vpc.md) | lambda, vpc, subnetz, eni, netzwerkschnittstelle, AWSLambdaVPCAccessExecutionRole, private |
| [Funktion darf Laufzeiten aufzeichnen (X-Ray)](lambda/funktion-darf-laufzeiten-aufzeichnen-x-ray.md) | lambda, x-ray, tracing, puttracesegments, AWSXRayDaemonWriteAccess |
| [Code: Antwort an eine API geben](lambda/code-antwort-an-eine-api-geben.md) | python, api gateway, function url, http, json antwort, statuscode, headers |
| [Code: Eintrag aus Tabelle lesen](lambda/code-eintrag-aus-tabelle-lesen.md) | python, boto3, dynamodb, get_item, lambda code, lesen |
| [Code: Eintrag in Tabelle speichern](lambda/code-eintrag-in-tabelle-speichern.md) | python, boto3, dynamodb, put_item, lambda code |
| [Code: Datei aus S3 lesen](lambda/code-datei-aus-s3-lesen.md) | python, boto3, get_object, s3 event, trigger, records, lambda code |
| [Code: Datei in S3 speichern](lambda/code-datei-in-s3-speichern.md) | python, boto3, put_object, lambda code, handler, s3 schreiben |
| [Code: Passwort lesen (Secret)](lambda/code-passwort-lesen-secret.md) | python, boto3, secretsmanager, get_secret_value, json, lambda code |
| [Code: Nachricht schicken (SNS)](lambda/code-nachricht-schicken-sns.md) | python, boto3, sns, publish, lambda code |
| [Code: Nachrichten aus Queue verarbeiten](lambda/code-nachrichten-aus-queue-verarbeiten.md) | python, sqs, records, body, lambda code, queue |

## Datenbank (RDS)

| Muster | Stichwörter |
|---|---|
| [Darf ohne Passwort an die Datenbank](rds/darf-ohne-passwort-an-die-datenbank.md) | rds, iam authentication, rds-db:connect, datenbank, token |
| [Darf Datenbank sichern](rds/darf-datenbank-sichern.md) | rds, snapshot, backup, createdbsnapshot |
| [Darf Datenbank starten und stoppen](rds/darf-datenbank-starten-und-stoppen.md) | rds, startdbinstance, stopdbinstance, kosten sparen |

## DNS (Route 53)

| Muster | Stichwörter |
|---|---|
| [Darf DNS-Einträge ändern](route53/darf-dns-eintraege-aendern.md) | route53, dns, record, changeresourcerecordsets, hosted zone |

## Dateien (S3)

| Muster | Stichwörter |
|---|---|
| [Darf Bucket-Einstellungen ändern](s3/darf-bucket-einstellungen-aendern.md) | s3, versioning, lifecycle, verschlüsselung einstellen, putbucketversioning, putencryptionconfiguration, bucket policy setzen |
| [Bucket: anderes Konto darf lesen](s3/bucket-anderes-konto-darf-lesen.md) | s3, cross account, anderes konto, bucket policy, principal aws |
| [Bucket: nur CloudFront darf lesen (OAC)](s3/bucket-nur-cloudfront-darf-lesen-oac.md) | s3, cloudfront, oac, origin access control, statische webseite, privat, aws:sourcearn |
| [Bucket: CloudTrail darf speichern](s3/bucket-cloudtrail-darf-speichern.md) | s3, cloudtrail, trail, audit, bucket policy, bucket-owner-full-control |
| [Bucket: CloudWatch darf Logs speichern](s3/bucket-cloudwatch-darf-logs-speichern.md) | s3, cloudwatch logs, export, createexporttask, bucket policy |
| [Bucket: nur mit HTTPS](s3/bucket-nur-mit-https.md) | s3, bucket policy, https, tls, securetransport, verschlüsselung in transit, deny |
| [Bucket: nur aus dem eigenen Netz](s3/bucket-nur-aus-dem-eigenen-netz.md) | s3, vpc endpoint, gateway endpoint, aws:sourcevpce, privat, deny |
| [Bucket: alle dürfen lesen](s3/bucket-alle-duerfen-lesen.md) | s3, public, öffentlich, static website hosting, principal *, getobject |
| [Darf nur eine einzige Datei lesen](s3/darf-nur-eine-einzige-datei-lesen.md) | s3, getobject, einzelne datei, genau ein objekt, config, key |
| [Darf Dateien lesen](s3/darf-dateien-lesen.md) | s3, getobject, lesen, download, read |
| [Darf Dateien lesen, speichern, löschen](s3/darf-dateien-lesen-speichern-loeschen.md) | s3, listbucket, getobject, putobject, deleteobject, vollzugriff auf einen bucket |
| [Alte Dateien automatisch löschen (Lifecycle)](s3/alte-dateien-automatisch-loeschen-lifecycle.md) | s3, lifecycle, ablaufen, löschen nach tagen, glacier, transition, expiration |
| [Löschen verbieten](s3/loeschen-verbieten.md) | s3, deleteobject, löschen verbieten, deny, schutz |
| [Darf Dateien sehen und lesen](s3/darf-dateien-sehen-und-lesen.md) | s3, read only, nur lesen, listbucket, getobject, auflisten |
| [Bucket: nur verschlüsselt hochladen (KMS)](s3/bucket-nur-verschluesselt-hochladen-kms.md) | s3, verschlüsselung, sse-kms, server-side-encryption, deny, putobject, kms |
| [Jeder nur in seinem Ordner](s3/jeder-nur-in-seinem-ordner.md) | s3, home ordner, aws:username, s3:prefix, listbucket, pro benutzer, variable |
| [Darf nur in einen Ordner speichern](s3/darf-nur-in-einen-ordner-speichern.md) | s3, putobject, schreiben, upload, präfix, prefix, ordner, reports, least privilege |
| [S3 darf in zweiten Bucket kopieren (Replikation)](s3/s3-darf-in-zweiten-bucket-kopieren-replikation.md) | s3, replikation, replication, crr, srr, kopie, zweiter bucket |

## Passwörter, Werte und Schlüssel (Secrets Manager, SSM, KMS)

| Muster | Stichwörter |
|---|---|
| [Darf Schlüssel benutzen (KMS)](secrets-ssm-kms/darf-schluessel-benutzen-kms.md) | kms, verschlüsseln, entschlüsseln, decrypt, encrypt, generatedatakey, customer managed key |
| [Schlüssel: AWS-Dienst darf ihn benutzen](secrets-ssm-kms/schluessel-aws-dienst-darf-ihn-benutzen.md) | kms, key policy, service principal, cloudwatch logs, kms:viaservice, verschlüsselte logs |
| [Schlüssel: Standard-Rechte](secrets-ssm-kms/schluessel-standard-rechte.md) | kms, key policy, schlüsselrichtlinie, root, enable iam user permissions |
| [Darf ein Passwort lesen (Secret)](secrets-ssm-kms/darf-ein-passwort-lesen-secret.md) | secrets manager, getsecretvalue, secret, passwort |
| [Darf gespeicherte Werte lesen (Parameter Store)](secrets-ssm-kms/darf-gespeicherte-werte-lesen-parameter-store.md) | ssm, parameter store, getparameter, konfiguration, securestring |
| [Darf Befehle auf Servern ausführen (Run Command)](secrets-ssm-kms/darf-befehle-auf-servern-ausfuehren-run-command.md) | ssm, run command, sendcommand, aws-runshellscript, befehl ausführen |

## Nachrichten (SQS, SNS)

| Muster | Stichwörter |
|---|---|
| [EventBridge darf Nachrichten schicken (SNS)](sqs-sns/eventbridge-darf-nachrichten-schicken-sns.md) | sns, eventbridge, regel, publish, topic policy |
| [S3 darf Nachrichten schicken (SNS)](sqs-sns/s3-darf-nachrichten-schicken-sns.md) | sns, topic policy, s3 event, publish, benachrichtigung |
| [Darf Nachrichten schicken (SNS)](sqs-sns/darf-nachrichten-schicken-sns.md) | sns, publish, benachrichtigung, mail, alarm |
| [S3 darf in die Queue schreiben](sqs-sns/s3-darf-in-die-queue-schreiben.md) | sqs, queue policy, s3 event notification, sendmessage, aws:sourcearn |
| [Darf Nachrichten senden und abholen (SQS)](sqs-sns/darf-nachrichten-senden-und-abholen-sqs.md) | sqs, sendmessage, receivemessage, deletemessage, queue, warteschlange |

## Rollen: welcher Dienst darf sie benutzen? (Trust Policy)

| Muster | Stichwörter |
|---|---|
| [Rolle für anderes Konto (External ID)](rollen/rolle-fuer-anderes-konto-external-id.md) | trust, cross account, anderes konto, externalid, external id, assume role, drittanbieter |
| [Rolle für API Gateway](rollen/rolle-fuer-api-gateway.md) | trust, assume role, vertrauen, api gateway, cloudwatch logs api |
| [Rolle für CodeBuild](rollen/rolle-fuer-codebuild.md) | trust, assume role, vertrauen, codebuild, build |
| [Rolle für CodePipeline](rollen/rolle-fuer-codepipeline.md) | trust, assume role, vertrauen, codepipeline, pipeline, ci/cd |
| [Rolle für Server (EC2)](rollen/rolle-fuer-server-ec2.md) | trust, assume role, vertrauen, ec2, instance profile, instanzprofil |
| [Rolle für Container (ECS)](rollen/rolle-fuer-container-ecs.md) | trust, assume role, vertrauen, ecs, fargate, task role, task execution role |
| [Rolle für Benutzer, nur mit MFA](rollen/rolle-fuer-benutzer-nur-mit-mfa.md) | trust, assume role, mfa, admin rolle, eigenes konto, multifactor |
| [Rolle für EventBridge](rollen/rolle-fuer-eventbridge.md) | trust, assume role, vertrauen, eventbridge, events, regel, ziel, target |
| [Rolle für Lambda](rollen/rolle-fuer-lambda.md) | trust, assume role, vertrauen, lambda, ausführungsrolle, execution role |
| [Rolle für Lambda@Edge](rollen/rolle-fuer-lambda-edge.md) | trust, lambda@edge, cloudfront, edgelambda |
| [Rolle, die nur eine andere Rolle benutzen darf](rollen/rolle-die-nur-eine-andere-rolle-benutzen-darf.md) | trust, assume role, principal rolle, rollenkette, role chaining |
| [Rolle für Datenbank-Überwachung (RDS)](rollen/rolle-fuer-datenbank-ueberwachung-rds.md) | trust, assume role, vertrauen, rds, enhanced monitoring |
| [Rolle für S3-Kopien (Replikation)](rollen/rolle-fuer-s3-kopien-replikation.md) | trust, assume role, vertrauen, s3, replikation, replication |
| [Rolle für Step Functions](rollen/rolle-fuer-step-functions.md) | trust, assume role, vertrauen, step functions, state machine, workflow |
| [Rolle für Netz-Logs (Flow Logs)](rollen/rolle-fuer-netz-logs-flow-logs.md) | trust, assume role, vertrauen, vpc, flow logs, netzwerk-logs |

## Netz (VPC)

| Muster | Stichwörter |
|---|---|
| [Netz-Logs dürfen gespeichert werden (Flow Logs)](vpc/netz-logs-duerfen-gespeichert-werden-flow-logs.md) | vpc, flow logs, netzwerk-logs, logs, rolle |
| [Was über den Endpoint erlaubt ist](vpc/was-ueber-den-endpoint-erlaubt-ist.md) | privatelink, interface endpoint, endpoint policy, secrets manager, privat |
| [Ohne Internet nur auf einen Bucket](vpc/ohne-internet-nur-auf-einen-bucket.md) | vpc endpoint, gateway endpoint, endpoint policy, s3, privat, privatelink |
