[Startseite](../README.md) · [Policys](../Policy/INDEX.md)

# Alle Anleitungen

Mit Ctrl+F nach einem Stichwort suchen. Klick auf den Dienst öffnet seine eigene Seite.

Mit KI-Unterstützung (Claude) erstellt. Die `aws`-Befehle sind gegen die Hilfe der AWS CLI geprüft. Die Anleitungen sind nicht Schritt für Schritt in AWS nachgespielt, und Menünamen in der Konsole können abweichen.

Neue eigene Anleitung: `_vorlage.md` kopieren.

## Komplette Abläufe

| Ablauf | Stichwörter |
|---|---|
| [CPU-Alarm, der eine Mail schickt und eine Instanz dazunimmt](ablaeufe/alarm-mit-mail-und-skalierung.md) | cloudwatch alarm, cpuutilization, autoscalinggroupname, sns, mail, email, pendingconfirmation, einfache skalierung, simple scaling, plus eine instanz, alarm testen, set-alarm-state, period 300 |
| [Container-Webseite auf Fargate mit Logs in CloudWatch](ablaeufe/container-webseite-fargate-mit-logs.md) | ecs, fargate, container, webseite, öffentliches image, httpd, task definition, aufgabendefinition, einstiegspunkt, entrypoint, befehl, command, awslogs, protokollgruppe, log group, öffentliche ip, service, ohne load balancer |
| [Interne Namen in der VPC mit Route 53 (A-Record und CNAME)](ablaeufe/interne-dns-namen-route53.md) | route 53, private hosted zone, privat gehostete zone, interner name, a record, cname, zweiter name, ttl, dig, nslookup, enablednshostnames, enablednssupport, vpc dns, nxdomain |
| [Lambda schreibt Dateien in einen privaten S3-Bucket](ablaeufe/lambda-schreibt-in-s3.md) | lambda, python, s3, putobject, ausführungsrolle, execution role, least privilege, reports, präfix, block public access, test event, accessdenied |
| [Load Balancer mit Auto Scaling über zwei Zonen](ablaeufe/load-balancer-mit-auto-scaling.md) | alb, load balancer, auto scaling group, asg, target group, zielgruppe, launch template, startvorlage, zwei az, health check, /health, elb health check, unhealthy, 502, 504, min max desired |
| [Statische Webseite auf S3 mit eigener Fehlerseite](ablaeufe/statische-webseite-s3-mit-fehlerseite.md) | s3, static website hosting, statische webseite, index.html, error.html, fehlerseite, 404, 403, bucket policy, öffentlich, block public access, acl gesperrt, website endpoint |
| [Eigene VPC mit öffentlicher und privater Instanz](ablaeufe/vpc-oeffentliche-und-private-instanz.md) | vpc, subnetz, öffentlich, privat, internet gateway, route table, routing-tabelle, ohne nat, private instanz, sg referenz, python http.server, curl intern, isoliert |
| [Webserver auf EC2, öffentlich erreichbar, ohne SSH](ablaeufe/webserver-ec2-oeffentlich.md) | ec2, webserver, httpd, apache, user data, benutzerdaten, instance-id, statusseite, port 80, kein ssh, port 22 zu, öffentliche ip, amazon linux 2023 |

## [EC2](ec2/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Defekte Instanz: SSH geht nicht mehr](ec2/aufgaben/ssh-geht-nicht.md) | fehlersuche, troubleshooting, ssh, port 22, connection timed out, permission denied, connection refused, instanz gestoppt, security group, meine ip, öffentliche ip, route table, network acl |
| [Eigenes AMI aus einer Instanz erstellen und davon starten](ec2/ami-aus-instanz-erstellen.md) | ami, image, golden image, create-image, eigenes abbild, no-reboot, deregister, snapshot, owners self, vorlage, launch template ami |
| [Elastic IP anlegen und einer Instanz zuweisen](ec2/elastic-ip-zuweisen.md) | elastic ip, eip, feste ip, statische ip, allocate-address, associate-address, release-address, öffentliche ip bleibt, kosten |
| [IMDSv2: Metadaten mit Token abfragen (Instance-ID, AZ, IP)](ec2/imdsv2-metadaten-mit-token-abfragen.md) | imdsv2, imds, instance metadata, metadaten, token, put, 169.254.169.254, instance-id, http-tokens required, 401 unauthorized, curl, hop limit |
| [Key Pair anlegen, importieren und löschen](ec2/key-pair-anlegen.md) | key pair, schlüsselpaar, ssh key, pem, ppk, rsa, ed25519, create-key-pair, import-key-pair, private key, chmod 400 |
| [Launch Template für einen Webserver anlegen und neue Version erstellen](ec2/launch-template-anlegen.md) | launch template, startvorlage, version, default version, $latest, user data base64, auto scaling, security group im template, imdsv2, create-launch-template |
| [Security Group für einen Webserver ohne SSH anlegen](ec2/security-group-webserver-ohne-ssh.md) | security group, sg, port 80, port 443, kein ssh, port 22, inbound, eingehend, firewall, source group, alb, webserver |
| [Webserver im privaten Subnetz ohne Internet (Python statt httpd)](ec2/webserver-im-privaten-subnetz-ohne-internet.md) | privates subnetz, private subnet, kein internet, ohne nat, ohne öffentliche ip, user data, python, http.server, httpd fehlt, dnf scheitert, curl error 28, timeout, unable to find a match, systemd, get-console-output, systemlog, nur aus der vpc erreichbar |
| [Webserver mit User Data starten, der seine Instance-ID zeigt](ec2/webserver-mit-user-data-und-imdsv2.md) | ec2, run-instances, user data, benutzerdaten, webserver, apache, httpd, dnf, amazon linux 2023, instance-id, imdsv2, kein key pair, öffentliche ip, startseite |

## [EBS](ebs/README.md)

| Seite | Stichwörter |
|---|---|
| [EBS-Snapshot erstellen und daraus ein Volume wiederherstellen](ebs/snapshot-erstellen-und-wiederherstellen.md) | ebs, snapshot, backup, sicherung, create-snapshot, wiederherstellen, restore, volume aus snapshot, andere az, delete-snapshot |
| [EBS-Volume anlegen, anhängen, formatieren und mounten](ebs/volume-anlegen-anhaengen-mounten.md) | ebs, volume, datenträger, attach-volume, mkfs, xfs, mount, fstab, uuid, nofail, lsblk, nvme, /data, gleiche az |
| [EBS-Volume vergrössern und Dateisystem erweitern](ebs/volume-vergroessern.md) | ebs, volume vergrössern, resize, modify-volume, elastic volumes, growpart, xfs_growfs, resize2fs, partition, optimizing, speicher voll, root volume |

## [EC2 Auto Scaling](auto-scaling/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Zu festen Zeiten mehr Instanzen laufen lassen](auto-scaling/aufgaben/feste-zeiten-skalieren.md) | geplante aktion, scheduled action, scheduled scaling, uhrzeit, büroöffnungszeiten, nachts herunterfahren, cron, zeitzone, kosten sparen |
| [Auto Scaling Group mit Launch Template hinter einem ALB](auto-scaling/asg-mit-launch-template-hinter-alb.md) | auto scaling group, asg, launch template, alb, target group, min max desired, zwei az, health check type elb, grace period, gruppenmetriken, enable-metrics-collection, selbstheilung |
| [Instance Refresh: laufende Instanzen auf neue Launch-Template-Version bringen](auto-scaling/instance-refresh.md) | instance refresh, rolling update, neue version, launch template version, start-instance-refresh, min healthy percentage, instance warmup, skip matching, rollback, instanzen ersetzen |
| [Skalierung mit künstlicher CPU-Last testen](auto-scaling/skalierung-mit-last-testen.md) | lasttest, cpu last, stress, yes, scale out testen, scale in, run command, scaling activities, cpuutilization, detailed monitoring, skaliert nicht |
| [Target Tracking Scaling Policy auf CPU-Auslastung](auto-scaling/target-tracking-cpu.md) | target tracking, scaling policy, skalierungsrichtlinie, cpu, ASGAverageCPUUtilization, zielwert 50, put-scaling-policy, alarmhigh, alarmlow, scale out, scale in, cloudwatch alarm |

## [Elastic Load Balancing](elb/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Zwei Anwendungen hinter einem Load Balancer (nach Pfad)](elb/aufgaben/zwei-anwendungen-ein-load-balancer.md) | pfadbasiert, path based routing, listener rule, listener-regel, /api/*, zwei target groups, priorität, fixed response, host header |
| [Application Load Balancer mit Target Group und HTTP-Listener anlegen](elb/alb-mit-target-group-anlegen.md) | alb, application load balancer, target group, zielgruppe, listener, port 80, health check, internet-facing, zwei az, register-targets, dns name, lastverteilung |
| [Health Check der Target Group einstellen und unhealthy Ziele finden](elb/health-check-einstellen-und-fehler-finden.md) | health check, unhealthy, healthy, target health, describe-target-health, matcher, 403, 502, 503, timeout, reason code, health check path, target.timeout, responsecodemismatch |
| [HTTPS-Listener mit ACM-Zertifikat und Umleitung von HTTP auf HTTPS](elb/https-listener-mit-acm-und-umleitung.md) | https, port 443, acm, zertifikat, certificate, tls, ssl, redirect, umleitung, http auf https, 301, dns validierung, cname, route 53, ssl policy, selbstsigniert |

## [Lambda](lambda/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Defekte Lambda-Funktion: S3-Dateien werden nicht aufgelistet](lambda/aufgaben/funktion-kann-bucket-nicht-lesen.md) | troubleshooting, fehlersuche, lambda, s3, listbucket, getobject, accessdenied, umgebungsvariable, bucket_name, timeout, handler, logs, statuscode 500 |
| [Lambda-Code ändern und neu deployen](lambda/code-aendern-und-deployen.md) | lambda, code ändern, deploy, update function code, zip, neu hochladen, timeout, memory, handler ändern, function updated, konfiguration |
| [Lambda über eine Function URL erreichbar machen](lambda/function-url.md) | lambda, function url, url, https, öffentlich, auth type, NONE, AWS_IAM, InvokeFunctionUrl, cors, curl, 403 forbidden, ohne api gateway |
| [Lambda-Funktion in Python mit eigener Ausführungsrolle erstellen](lambda/funktion-mit-eigener-rolle-erstellen.md) | lambda, funktion erstellen, create function, python, execution role, ausführungsrolle, trust policy, zip, deployment, handler, lambda_function, AWSLambdaBasicExecutionRole |
| [Lambda-Funktion in eine VPC hängen](lambda/lambda-in-vpc.md) | lambda, vpc, private subnetze, security group, vpc-config, AWSLambdaVPCAccessExecutionRole, eni, rds aus lambda, nat gateway, internetzugriff, vpc endpoint, timeout |
| [Lambda bei S3-Upload starten (S3-Trigger)](lambda/s3-trigger.md) | lambda, s3 trigger, s3 event, upload, objectcreated, event notification, bucket notification, add-permission, resource-based policy, prefix, suffix, unquote_plus |
| [Lambda verarbeitet Nachrichten aus einer SQS-Queue (SQS-Trigger)](lambda/sqs-trigger.md) | lambda, sqs trigger, event source mapping, queue, batch size, visibility timeout, AWSLambdaSQSQueueExecutionRole, worker, nachrichten verarbeiten, ReportBatchItemFailures |
| [Lambda mit Test-Event aufrufen und Logs prüfen](lambda/test-event-und-logs-pruefen.md) | lambda, test event, testen, invoke, payload, logs, cloudwatch logs, log group, /aws/lambda, fehler finden, logs tail, accessdenied |
| [Umgebungsvariablen einer Lambda-Funktion setzen](lambda/umgebungsvariablen-setzen.md) | lambda, umgebungsvariablen, environment variables, env, os.environ, konfiguration, tabellenname, bucketname, update function configuration, variables |
| [Lambda nach Zeitplan starten (EventBridge)](lambda/zeitplan-mit-eventbridge.md) | lambda, zeitplan, schedule, cron, rate, eventbridge trigger, cloudwatch events, regelmässig, täglich, alle 5 minuten, add trigger |

## [ECS (Fargate)](ecs/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Passwort sicher in einen Container geben](ecs/aufgaben/passwort-sicher-in-den-container.md) | secrets, valuefrom, secrets manager, parameter store, umgebungsvariable, execution role, getsecretvalue, resourceinitializationerror, kein klartext |
| Aufgabe: [Container-Service mit zwei Tasks hinter einem Load Balancer](ecs/aufgaben/zwei-tasks-hinter-load-balancer.md) | fargate, service, zwei tasks, desired count 2, alb, target group ip, zwei az, hochverfügbar, whoami, health check 404 |
| [Cluster und Task Definition für Fargate anlegen (Execution Role, Logs, Port Mapping)](ecs/cluster-und-task-definition-fargate.md) | ecs, fargate, cluster, task definition, taskdefinition, execution role, ecsTaskExecutionRole, awslogs, cloudwatch logs, port mapping, containerport, awsvpc, cpu, memory, register-task-definition |
| [ECS Exec: Shell in einem laufenden Fargate-Container öffnen](ecs/ecs-exec-shell-im-container.md) | ecs exec, execute-command, enable-execute-command, shell im container, ssm, session manager plugin, ssmmessages, task role, debuggen, ExecuteCommandAgent, /bin/sh |
| [Fehlersuche: Tasks starten und stoppen sofort wieder](ecs/fehlersuche-tasks-stoppen-sofort.md) | ecs, fargate, task stoppt, stopped task, stoppedreason, stopcode, CannotPullContainerError, ResourceInitializationError, essential container exited, exit code, health check, unhealthy, service events, fehlersuche, troubleshooting |
| [Neues Image in einen laufenden Service ausrollen](ecs/neues-image-ausrollen.md) | ecs, deployment, neues image, update-service, neue revision, task definition revision, rolling update, force-new-deployment, v2, rollout, image tauschen, ausrollen |
| [Service Auto Scaling auf CPU einrichten (Target Tracking)](ecs/service-auto-scaling-cpu.md) | ecs, service auto scaling, application auto scaling, target tracking, cpu, ECSServiceAverageCPUUtilization, desiredcount, min max, skalieren, register-scalable-target, put-scaling-policy |
| [Service mit 2 Tasks in 2 AZ hinter einem ALB (Target Type ip)](ecs/service-hinter-alb-zwei-az.md) | ecs, fargate, service, create-service, desired count, application load balancer, alb, target group, target type ip, awsvpc, security group, assign public ip, zwei az, multi az, listener |

## [ECR](ecr/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Image von Docker Hub über ECR holen (Pull-Through-Cache)](ecr/aufgaben/docker-hub-pull-through-cache.md) | pull through cache, docker hub, registry-1.docker.io, ecr-pullthroughcache, access token, secret, batchimportupstreamimage, createrepository, rate limit, traefik whoami |
| [Lifecycle Policy setzen, damit alte Images automatisch gelöscht werden](ecr/lifecycle-policy-setzen.md) | ecr, lifecycle policy, lebenszyklus, alte images löschen, untagged, expire, imagecountmorethan, sinceimagepushed, rulepriority, aufräumen, cleanup |
| [Repository mit Scan on push anlegen und Image bauen, taggen, pushen](ecr/repository-anlegen-image-pushen.md) | ecr, repository, docker push, image hochladen, tag, scan on push, tag immutability, get-login-password, docker login, registry, dockerfile, build |
| [Scan-Ergebnis eines Images ansehen](ecr/scan-ergebnis-ansehen.md) | ecr, image scan, scan on push, schwachstellen, vulnerabilities, cve, findings, severity, critical, high, basic scanning, describe-image-scan-findings |

## [VPC](vpc/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [VPC planen, wenn nur die Anzahl Hosts gegeben ist](vpc/aufgaben/subnetze-nach-anzahl-hosts.md) | cidr berechnen, subnetting, subnetzmaske, anzahl hosts, nutzbare adressen, 5 reservierte, /26, /25, /24, main route table, haupt-routing-tabelle, network acl, http https |
| [Eigene VPC mit öffentlichen und privaten Subnetzen über zwei AZ anlegen](vpc/eigene-vpc-mit-subnetzen-anlegen.md) | vpc, eigene vpc, subnet, subnetz, public subnet, private subnet, internet gateway, igw, route table, routing, availability zone, az, dns hostnames, map public ip, 0.0.0.0/0 |
| [Fehlersuche: Instanz nicht erreichbar (Prüfreihenfolge)](vpc/fehlersuche-instanz-nicht-erreichbar.md) | fehlersuche, troubleshooting, nicht erreichbar, timeout, connection refused, verbindung verweigert, 403, security group, nacl, route table, internet gateway, öffentliche ip, ssm offline, reachability analyzer |
| [VPC Flow Logs in eine CloudWatch Log Group schreiben](vpc/flow-logs-aktivieren.md) | flow logs, flow log, vpc flow logs, netzwerk-logs, cloudwatch logs, log group, reject, accept, traffic type, iam rolle, vpc-flow-logs.amazonaws.com, fehlersuche netzwerk |
| [NAT Gateway für private Subnetze einrichten](vpc/nat-gateway-fuer-private-subnetze.md) | nat gateway, nat, private subnet, privates subnetz, elastic ip, eip, route table, 0.0.0.0/0, ausgehend internet, outbound, ssm agent, dnf install, available |
| [Network ACL für ein Subnetz anlegen](vpc/network-acl-anlegen.md) | network acl, nacl, acl, subnetz firewall, stateless, ephemeral ports, rule number, deny, allow, inbound, outbound, 1024-65535, ip sperren |
| [Security Groups für Web- und Datenbankschicht, mit Verweis auf andere Security Group](vpc/security-groups-mit-sg-referenz.md) | security group, sg, firewall, inbound rule, eingehend, source security group, sg referenz, sg-chaining, alb sg, web sg, db sg, port 80, port 443, port 3306, port 5432, least privilege |
| [VPC Endpoints: Gateway Endpoint für S3 und Interface Endpoints für Session Manager](vpc/vpc-endpoints-s3-und-ssm.md) | vpc endpoint, gateway endpoint, interface endpoint, privatelink, s3 endpoint, ssm, ssmmessages, ec2messages, session manager, private dns, ohne internet, kein nat, endpoint sg, port 443 |
| [Zwei VPCs mit VPC Peering verbinden](vpc/vpc-peering-einrichten.md) | vpc peering, peering connection, pcx, zwei vpcs verbinden, accept, route table, peer vpc, cidr überlappung, nicht transitiv, security group peer, private ip |

## [Route 53](route53/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [DNS-Einträge für eine Domain anlegen (A, CNAME, MX, TXT)](route53/aufgaben/a-cname-mx-txt-eintragen.md) | hosted zone, a record, cname, www, mx, mailserver, priorität, txt, verifizierung, apex, zonenspitze, dig, subdomain |
| [Alias-Record auf Load Balancer oder CloudFront setzen](route53/alias-auf-alb-oder-cloudfront.md) | route53, alias, alias record, a record alias, alb, load balancer, cloudfront, distribution, zone apex, canonicalhostedzoneid, z2fdtndataqyw2, evaluate target health, cname, dns |
| [Health Check anlegen und Failover-Routing (Primary/Secondary) einrichten](route53/health-check-und-failover-routing.md) | route53, health check, failover, failover routing, primary, secondary, active-passive, set identifier, healthcheckid, evaluate target health, dns failover, zweite region, ausfallsicherheit, route53_healthchecks |
| [Hosted Zone anlegen und A-Record eintragen (öffentlich und privat)](route53/hosted-zone-und-a-record.md) | route53, route 53, hosted zone, public hosted zone, private hosted zone, a record, a-eintrag, dns, record, ttl, change-resource-record-sets, upsert, name server, ns, vpc dns |

## [CloudFront](cloudfront/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Statische Webseite weltweit und nur über HTTPS ausliefern](cloudfront/aufgaben/webseite-weltweit-mit-https.md) | cloudfront, s3, https erzwingen, redirect http to https, default root object, index.html, kontaktseite, statische webseite, oac, acm, zertifikat, us-east-1 |
| [Distribution vor privatem S3-Bucket mit OAC](cloudfront/distribution-vor-privatem-s3-mit-oac.md) | cloudfront, distribution, cdn, oac, origin access control, s3 origin, privat, bucket policy, aws:sourcearn, default root object, index.html, cache policy, redirect-to-https, custom error response |
| [Eigene Domain mit ACM-Zertifikat an die Distribution hängen](cloudfront/eigene-domain-mit-acm-zertifikat.md) | cloudfront, eigene domain, custom domain, alternate domain name, cname, alias, acm, zertifikat, us-east-1, sni-only, route 53, alias record, a record, aaaa, Z2FDTNDATAQYW2, https |
| [Invalidation auslösen, damit neue Inhalte sichtbar werden](cloudfront/invalidation.md) | cloudfront, invalidation, invalidierung, cache leeren, cache löschen, alte version, neue inhalte, create-invalidation, paths, wildcard, /* |

## [Certificate Manager (ACM)](acm/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [HTTPS ohne eigene Domain: Zertifikat selbst machen und importieren](acm/aufgaben/eigenes-zertifikat-importieren.md) | zertifikat importieren, import certificate, selbstsigniert, self-signed, openssl, pem, private key, https listener, ohne domain, 443 |
| [Zertifikat anfordern und per DNS über Route 53 validieren](acm/zertifikat-anfordern-dns-validierung.md) | acm, certificate manager, zertifikat, certificate, tls, ssl, https, dns validierung, dns validation, cname, route 53, us-east-1, pending validation, issued |

## [API Gateway](api-gateway/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [API zum Speichern, Lesen und Löschen (API Gateway, Lambda, DynamoDB)](api-gateway/aufgaben/crud-api-mit-lambda-und-dynamodb.md) | api, crud, http api, routen, put, get, delete, items, lambda, dynamodb, serverless, routekey, internal server error |
| [HTTP API mit Lambda-Integration, Routen GET/POST und CORS](api-gateway/http-api-mit-lambda.md) | api gateway, http api, apigatewayv2, lambda integration, route, GET, POST, cors, $default stage, auto deploy, invoke url, payload format 2.0, routeKey, 403, 500 |
| [REST API mit Ressource, Methoden GET/POST, Lambda-Proxy und Stage](api-gateway/rest-api-mit-methoden-und-stage.md) | api gateway, rest api, resource, ressource, method, methode, lambda proxy, AWS_PROXY, deployment, stage, prod, invoke url, 502 bad gateway, enable cors, test-invoke-method |

## [S3](s3/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Gelöschte oder überschriebene Datei zurückholen](s3/aufgaben/geloeschte-datei-wiederherstellen.md) | versioning, versionierung, delete marker, löschmarkierung, wiederherstellen, alte version, versionen anzeigen, versehentlich gelöscht |
| [Bucket privat anlegen, Versioning und SSE-KMS einschalten](s3/bucket-privat-versioning-verschluesselung.md) | s3, bucket, privat, block public access, versioning, versionierung, default encryption, sse-kms, kms, bucket key, verschlüsselung, create-bucket |
| [Event Notification an Lambda oder SQS einrichten](s3/event-notification-lambda-sqs.md) | s3, event notification, ereignis, objectcreated, trigger, lambda, sqs, queue, präfix, suffix, add-permission, queue policy, put-bucket-notification-configuration |
| [Lifecycle-Regel anlegen (Übergang, Ablauf, alte Versionen)](s3/lifecycle-regel.md) | s3, lifecycle, lebenszyklus, transition, glacier, standard-ia, expiration, ablauf, noncurrent version, alte versionen, multipart, präfix, kosten |
| [Presigned URL für ein privates Objekt erzeugen](s3/presigned-url.md) | s3, presigned url, presign, vorsigniert, temporärer link, download link, teilen, share, expires-in, ablaufzeit, privat, getobject |
| [Replikation in einen zweiten Bucket einrichten](s3/replikation.md) | s3, replikation, replication, crr, srr, cross-region, zweiter bucket, kopie, replication rule, iam rolle, versioning, replicationstatus, delete marker |
| [Static Website Hosting direkt aus S3](s3/static-website-hosting.md) | s3, static website hosting, statische webseite, website endpoint, index document, index.html, error document, öffentlich, public read, bucket policy, block public access, s3-website |

## [RDS](rds/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Datenbank entlasten mit einer Read Replica](rds/aufgaben/lesezugriffe-auf-read-replica.md) | read replica, lesereplikat, leselast, nur lesen, replikation, multi-az unterschied, backup retention, replica lag, promote |
| [RDS-Datenbank Multi-AZ, privat, Passwort in Secrets Manager](rds/datenbank-multi-az-mit-secrets-manager.md) | rds, create database, postgresql, mysql, multi-az, standby, private subnetze, public access no, manage master credentials, secrets manager, verschlüsselung, kms, db instance, create-db-instance |
| [DB Subnet Group und Security Group für RDS anlegen](rds/db-subnet-group-und-security-group.md) | rds, db subnet group, subnetzgruppe, private subnetze, zwei az, security group, sg-referenz, nur von app-sg, port 5432, port 3306, postgresql, mysql, datenbank netzwerk |
| [Multi-AZ-Failover auslösen und Ausfallzeit messen](rds/failover-ausloesen-und-zeit-messen.md) | rds, failover, multi-az, reboot with failover, force-failover, standby, ausfallzeit, downtime messen, events, multi-az instance failover completed, availability zone wechsel, endpoint |
| [Manuellen Snapshot erstellen und daraus wiederherstellen](rds/snapshot-und-restore.md) | rds, snapshot, db snapshot, backup, sicherung, restore, wiederherstellen, restore from snapshot, neue instanz, create-db-snapshot, restore-db-instance-from-db-snapshot |
| [Verbindung von EC2 zur RDS-Datenbank testen](rds/verbindung-von-ec2-testen.md) | rds, verbindung testen, connect, ec2, psql, mysql client, endpoint, port 5432, port 3306, secrets manager, get-secret-value, session manager, timeout, security group, verification |

## [DynamoDB](dynamodb/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Bestellungen eines Kunden finden, ohne die ganze Tabelle zu lesen](dynamodb/aufgaben/bestellungen-eines-kunden-finden.md) | query statt scan, gsi, global secondary index, partition key, sort key, bestellungen, kunde, status, begins_with, projection |
| [Items per CLI schreiben, lesen, abfragen, ändern und löschen](dynamodb/items-schreiben-lesen-abfragen.md) | dynamodb, item, put-item, get-item, query, scan, update-item, delete-item, batch-write-item, key-condition-expression, begins_with, gsi abfragen, expression-attribute-names, reserved word, condition-expression |
| [Point-in-time Recovery einschalten und Tabelle wiederherstellen](dynamodb/point-in-time-recovery.md) | dynamodb, pitr, point-in-time recovery, continuous backups, backup, restore, wiederherstellen, update-continuous-backups, restore-table-to-point-in-time, recovery period, latest restorable time, neue tabelle |
| [DynamoDB Streams aktivieren und an Lambda hängen](dynamodb/streams-aktivieren.md) | dynamodb, streams, stream, change data capture, new and old images, stream view type, latest stream arn, shard, get-records, lambda trigger, event source mapping, starting position |
| [Tabelle mit Partition Key, Sort Key und GSI anlegen](dynamodb/tabelle-mit-partition-sort-key-und-gsi.md) | dynamodb, tabelle, create-table, partition key, sort key, hash, range, gsi, global secondary index, projection, on-demand, pay_per_request, attribute definitions, key schema |
| [TTL aktivieren, damit Items von selbst ablaufen](dynamodb/ttl-aktivieren.md) | dynamodb, ttl, time to live, ablauf, ablaufzeit, expiration, epoch, unix zeit, sekunden, update-time-to-live, describe-time-to-live, automatisch löschen, session |

## [Step Functions](step-functions/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Ablauf mit Entscheidung bauen (Step Functions)](step-functions/aufgaben/ablauf-mit-entscheidung.md) | step functions, state machine, zustandsautomat, workflow, choice, task, lambda invoke, pass, succeed, fail, asl, jsonpath, bestellung prüfen |
| Aufgabe: [Fehler abfangen und Schritt wiederholen (Retry, Catch)](step-functions/aufgaben/fehler-abfangen-und-wiederholen.md) | retry, catch, wiederholen, fehlerbehandlung, states.all, backoffrate, maxattempts, intervalseconds, sns publish, benachrichtigung bei fehler |

## [EventBridge und Scheduler](eventbridge/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Mail bekommen, wenn eine EC2-Instanz stoppt](eventbridge/aufgaben/mail-wenn-instanz-stoppt.md) | event pattern, ereignismuster, ec2 instance state-change notification, stopped, terminated, sns, regel, rule, benachrichtigung |
| Aufgabe: [Funktion zu einer festen Zeit starten (EventBridge Scheduler)](eventbridge/aufgaben/zeitplan-mit-scheduler.md) | eventbridge scheduler, zeitplan, schedule, einmalig, at, cron, rate, zeitzone, europe/zurich, scheduler.amazonaws.com, flexible time window |
| [Eigener Event Bus, Regel darauf und Event per CLI senden](eventbridge/eigener-event-bus-und-events-senden.md) | eventbridge, event bus, custom event bus, eigener bus, put-events, event senden, source, detail-type, detail, regel auf bus, event-bus-name, FailedEntryCount, custom event |
| [EventBridge-Regel mit Event Pattern (Beispiel: S3-Upload an SQS)](eventbridge/regel-mit-event-pattern.md) | eventbridge, regel, rule, event pattern, ereignismuster, s3 object created, aws.s3, detail-type, put-rule, put-targets, test-event-pattern, queue policy, eventbridge auf bucket aktivieren |
| [EventBridge: Zeitplan anlegen (Regel oder Scheduler)](eventbridge/regel-mit-zeitplan.md) | eventbridge, zeitplan, schedule, cron, rate, scheduled rule, eventbridge scheduler, put-rule, put-targets, create-schedule, täglich, alle 5 minuten, utc, zeitzone |

## [SQS](sqs/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Nachrichten in fester Reihenfolge und ohne Doppelte (FIFO)](sqs/aufgaben/reihenfolge-ohne-doppelte.md) | fifo queue, .fifo, reihenfolge, message group id, deduplication id, content based deduplication, genau einmal, doppelte nachricht |
| [SQS: Nachricht senden, empfangen, löschen und Visibility Timeout](sqs/nachrichten-senden-empfangen-loeschen.md) | sqs, send-message, receive-message, delete-message, receipt handle, visibility timeout, long polling, wait time, purge, nachricht löschen, queue leeren, change-message-visibility |
| [Standard-Queue mit Dead-Letter Queue (maxReceiveCount)](sqs/queue-mit-dead-letter-queue.md) | sqs, queue, standard queue, dead-letter queue, dlq, redrive policy, maxReceiveCount, deadLetterTargetArn, redrive, kaputte nachricht, retention, create-queue, set-queue-attributes |

## [SNS](sns/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Jeder Empfänger bekommt nur seine Nachrichten](sns/aufgaben/nur-bestimmte-nachrichten-zustellen.md) | filter policy, filterrichtlinie, message attributes, messagebody, abonnement, sqs, fanout, bestellung, retoure |
| [SNS Fan-out: ein Topic an zwei SQS-Queues](sns/fanout-an-zwei-queues.md) | sns, sqs, fan-out, fanout, topic an queue, subscription sqs, queue policy, sqs:SendMessage, aws:SourceArn, raw message delivery, zwei queues, publish |
| [SNS-Topic mit E-Mail-Abo anlegen](sns/topic-mit-email-abo.md) | sns, topic, subscription, abo, e-mail, email, benachrichtigung, publish, pending confirmation, bestätigen, alarm benachrichtigung, notification |

## [IAM](iam/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [«AccessDenied» beheben, ohne zu viel zu erlauben](iam/aufgaben/accessdenied-beheben.md) | accessdenied, not authorized to perform, fehlersuche, explicit deny, implicit deny, bucket arn, objekt arn, least privilege, simulator, passrole |
| [IAM-Benutzer und Gruppe anlegen, Rechte über die Gruppe geben](iam/benutzer-und-gruppe-anlegen.md) | iam user, benutzer, gruppe, user group, add-user-to-group, attach-group-policy, konsolenzugang, login profile, passwort, readonlyaccess, least privilege |
| [Eigene IAM-Policy anlegen, anhängen und ändern](iam/eigene-policy-anlegen-und-anhaengen.md) | customer managed policy, eigene policy, create-policy, attach-role-policy, attach-group-policy, policy version, json editor, least privilege, resource arn, inline policy, put-role-policy |
| [MFA für einen IAM-Benutzer aktivieren und erzwingen](iam/mfa-fuer-benutzer-aktivieren.md) | mfa, multi-factor authentication, zwei-faktor, virtual mfa, authenticator app, totp, enable-mfa-device, create-virtual-mfa-device, aws:multifactorauthpresent, nur mit mfa, security credentials |
| [Passwort-Richtlinie für IAM-Benutzer setzen](iam/passwort-richtlinie-setzen.md) | password policy, passwort-richtlinie, kennwortrichtlinie, account settings, update-account-password-policy, mindestlänge, passwortablauf, max password age, password reuse, sonderzeichen |
| [Rechte mit dem IAM Policy Simulator prüfen](iam/policy-mit-simulator-pruefen.md) | policy simulator, simulate-principal-policy, simulate-custom-policy, allowed, implicitdeny, explicitdeny, rechte testen, berechtigung prüfen, least privilege, context keys, mfa, region |
| [Rolle für EC2 anlegen und als Instance Profile an die Instanz hängen](iam/rolle-fuer-ec2-mit-instance-profile.md) | iam role, rolle, instance profile, instanzprofil, trust policy, assume role, ec2 rolle, ssm core, amazonssmmanagedinstancecore, associate-iam-instance-profile, unable to locate credentials, service role |

## [Secrets Manager](secrets-manager/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Lambda liest ein Passwort aus Secrets Manager](secrets-manager/aufgaben/lambda-liest-secret.md) | secret, get_secret_value, lambda, umgebungsvariable, passwort nicht im code, getsecretvalue, arn mit zufallszeichen, sechs zeichen |
| [RDS-Masterpasswort von Secrets Manager verwalten und rotieren lassen](secrets-manager/rds-masterpasswort-von-secrets-manager-verwalten.md) | rds, masterpasswort, master user password, manage master credentials in aws secrets manager, manage-master-user-password, managed rotation, rotation rds, rotate-master-user-password, secret kms key, rds!db, rotationsplan, schedule expression |
| [Rotation für ein selbst angelegtes RDS-Secret mit Lambda einrichten](secrets-manager/rotation-mit-lambda-fuer-rds-secret.md) | rotation, secret rotieren, rotation function, lambda rotation, edit rotation, automatic rotation, single user, alternating users, rotate-secret, rotation-lambda-arn, rds secret, schedule expression, rotation fehlgeschlagen |
| [Secret in Secrets Manager anlegen und lesen](secrets-manager/secret-anlegen-und-lesen.md) | secrets manager, secret, geheimnis, create-secret, get-secret-value, secretstring, kms key, aws/secretsmanager, passwort speichern, api key, key/value, other type of secret |

## [KMS](kms/README.md)

| Seite | Stichwörter |
|---|---|
| [Eigenen KMS-Key mit Alias und automatischer Rotation anlegen](kms/eigenen-key-mit-alias-und-rotation.md) | kms, customer managed key, kundenverwalteter schlüssel, cmk, create-key, alias, create-alias, key rotation, schlüsselrotation, enable-key-rotation, symmetric, schedule-key-deletion |
| [Key Policy eines KMS-Keys anpassen](kms/key-policy-anpassen.md) | key policy, schlüsselrichtlinie, put-key-policy, get-key-policy, key users, key administrators, kms:decrypt, kms:viaservice, policy view, lockout, root, accessdenied kms |

## [Systems Manager (SSM)](ssm/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Private Datenbank vom eigenen PC erreichen, ohne offenen Port](ssm/aufgaben/private-datenbank-vom-eigenen-pc.md) | session manager, port forwarding, portweiterleitung, tunnel, rds, private datenbank, bastion, aws-startportforwardingsessiontoremotehost, session manager plugin |
| [Befehl mit Run Command auf Instanzen ausführen](ssm/run-command-ausfuehren.md) | run command, send-command, AWS-RunShellScript, befehl ausführen, mehrere instanzen, tag, get-command-invocation, ausgabe, standardoutput, ssm, ohne ssh |
| [Mit Session Manager auf eine Instanz statt SSH](ssm/session-manager-statt-ssh.md) | session manager, ssm, kein ssh, port 22 zu, start-session, managed node, ssm agent, AmazonSSMManagedInstanceCore, ping status online, vpc endpoint, ssmmessages, ec2messages |

## [SSM Parameter Store](ssm-parameter-store/README.md)

| Seite | Stichwörter |
|---|---|
| [Parameter nach Pfad lesen, Versionen und Verlauf ansehen](ssm-parameter-store/parameter-nach-pfad-lesen-und-versionen.md) | parameter hierarchie, pfad, path, get-parameters-by-path, recursive, get-parameters, get-parameter-history, version, label, label-parameter-version, getparametersbypath accessdenied |
| [Parameter als String und SecureString anlegen und lesen](ssm-parameter-store/string-und-securestring-anlegen-und-lesen.md) | parameter store, ssm parameter, put-parameter, get-parameter, securestring, string, stringlist, with-decryption, aws/ssm, kms key-id, konfiguration speichern, systems manager |

## [CloudWatch](cloudwatch/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Mail bekommen, wenn eine Lambda-Funktion Fehler hat](cloudwatch/aufgaben/alarm-wenn-lambda-fehler-hat.md) | alarm, lambda errors, fehler, sns, mail, metrik, summe, treat missing data, fehlende daten, insufficient data, überwachung |
| [CloudWatch-Alarm mit SNS-Benachrichtigung](cloudwatch/alarm-mit-sns.md) | cloudwatch, alarm, put-metric-alarm, sns, benachrichtigung, threshold, schwellwert, statistic, sum, average, period, evaluation periods, cpu alarm, lambda errors, treat missing data, set-alarm-state |
| [CloudWatch Agent auf EC2 installieren (RAM, Disk, Logdateien)](cloudwatch/cloudwatch-agent-auf-ec2.md) | cloudwatch agent, amazon-cloudwatch-agent, ec2, arbeitsspeicher, ram, memory, mem_used_percent, disk_used_percent, logdatei an cloudwatch, CWAgent, CloudWatchAgentServerPolicy, fetch-config, amazon linux 2023 |
| [CloudWatch-Dashboard anlegen](cloudwatch/dashboard-anlegen.md) | cloudwatch, dashboard, widget, put-dashboard, dashboard body, metrik widget, text widget, alarm widget, line graph, number, übersicht, get-dashboard |
| [Eigene Metrik an CloudWatch senden (Custom Metric)](cloudwatch/eigene-metrik-senden.md) | cloudwatch, eigene metrik, custom metric, put-metric-data, namespace, dimension, unit, einheit, list-metrics, get-metric-statistics, boto3 put_metric_data, metriken |
| [CloudWatch Logs Insights: Logs abfragen](cloudwatch/logs-insights-abfrage.md) | cloudwatch, logs insights, abfrage, query, fields, filter, stats, sort, limit, bin, @message, @timestamp, lambda report, fehler zählen, start-query, get-query-results |
| [Metric Filter: aus Log-Zeilen eine Metrik machen](cloudwatch/metric-filter-aus-logs.md) | metric filter, metrikfilter, logs, filter pattern, fehler zählen, ERROR, put-metric-filter, metric transformation, default value, alarm auf log, log group, put-log-events |

## [CloudTrail](cloudtrail/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Alle Änderungen im Konto dauerhaft aufzeichnen (Trail)](cloudtrail/aufgaben/trail-einrichten.md) | cloudtrail, trail, audit, protokoll, s3, multi-region, alle regionen, log file validation, protokolldateiprüfung, management events, verwaltungsereignisse |
| Aufgabe: [Herausfinden, wer etwas geändert oder gelöscht hat](cloudtrail/aufgaben/wer-hat-das-geloescht.md) | event history, ereignisverlauf, wer hat gelöscht, lookup-events, terminateinstances, deletebucket, username, source ip, 90 tage, untersuchung |

## [CloudFormation](cloudformation/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Webserver mit einer Vorlage aufbauen (CloudFormation)](cloudformation/aufgaben/webserver-als-vorlage.md) | template, vorlage, yaml, stack, ec2, security group, user data, fn::base64, sub, parameter, outputs, ami ssm parameter |
| [Drift eines Stacks erkennen](cloudformation/drift-erkennen.md) | drift, drift detection, detect-stack-drift, drifted, in_sync, modified, deleted, view drift results, describe-stack-resource-drifts, von hand geändert, abweichung, stack actions |
| [Stack aus einer Vorlage erstellen (Beispiel: privater S3-Bucket)](cloudformation/stack-aus-vorlage-erstellen.md) | cloudformation, cfn, stack, create-stack, template, vorlage, yaml, s3 bucket, upload a template file, deploy, rollback, create_failed, stack events, outputs |
| [Stack löschen, auch wenn es hängt (DELETE_FAILED)](cloudformation/stack-loeschen.md) | delete-stack, stack löschen, delete_failed, retain resources, force delete, deletionpolicy, retain, termination protection, bucket nicht leer, aufräumen, teardown, delete_complete |
| [Stack mit einem Change Set aktualisieren](cloudformation/stack-mit-change-set-aktualisieren.md) | change set, änderungssatz, create-change-set, execute-change-set, describe-change-set, stack update, aktualisieren, replacement, use-previous-template, usepreviousvalue, vorschau, update_complete |
| [Vorlage mit Parameters, Conditions und Outputs schreiben](cloudformation/vorlage-mit-parametern-und-outputs.md) | cloudformation template, parameters, parameter, outputs, export, importvalue, ref, getatt, sub, conditions, if, novalue, allowedvalues, aws::ec2::vpc::id, pseudo parameter, stackname |

# Nicht auf der Dienstliste

## [CodeBuild](codebuild/README.md)

| Seite | Stichwörter |
|---|---|
| [buildspec.yml für Docker-Build mit Push nach ECR (und imagedefinitions.json für ECS)](codebuild/buildspec-docker-ecr.md) | codebuild, buildspec, buildspec.yml, docker build, docker push, ecr login, pre_build, build, post_build, artifacts, imagedefinitions.json, image tag, phasen, yaml |
| [CodeBuild-Projekt anlegen, das ein Docker-Image baut und nach ECR pusht (Privileged Mode)](codebuild/projekt-docker-image-nach-ecr.md) | codebuild, build projekt, create-project, privileged mode, privilegiert, docker, ecr push, service role, s3 quelle, source.zip, start-build, build log, managed image |

## [CodePipeline](codepipeline/README.md)

| Seite | Stichwörter |
|---|---|
| [Pipeline Quelle → Build → Deploy auf ECS (mit imagedefinitions.json)](codepipeline/pipeline-s3-build-ecs-deploy.md) | codepipeline, pipeline, ci/cd, source stage, build stage, deploy stage, s3 quelle, codebuild, ecs deploy, imagedefinitions.json, artefakt, artifact store, versioning, automatisch ausrollen |
| [Pipeline von Hand starten, Fehler finden, Stage wiederholen](codepipeline/pipeline-starten-und-fehler-finden.md) | codepipeline, release change, start-pipeline-execution, pipeline fehlgeschlagen, failed, get-pipeline-state, errordetails, stage wiederholen, retry, build log, fehlersuche, troubleshooting |

## [EKS](eks/README.md)

| Seite | Stichwörter |
|---|---|
| [EKS-Cluster und Managed Node Group anlegen, kubectl verbinden (Vertiefung, Grundzüge)](eks/cluster-und-node-group-anlegen.md) | eks, kubernetes, k8s, cluster, node group, managed node group, kubectl, update-kubeconfig, cluster role, node role, AmazonEKSClusterPolicy, AmazonEKSWorkerNodePolicy, access entry, worker nodes |
| [Deployment und Service in EKS ausrollen (Vertiefung, Grundzüge)](eks/deployment-und-service.md) | eks, kubernetes, kubectl, deployment, service, clusterip, replicas, pod, manifest, yaml, kubectl apply, rollout status, namespace, ecr image |
| [Horizontal Pod Autoscaler auf CPU einrichten (Vertiefung, Grundzüge)](eks/horizontal-pod-autoscaler.md) | eks, kubernetes, hpa, horizontal pod autoscaler, autoscaling, pods skalieren, cpu, metrics server, kubectl autoscale, kubectl get hpa, averageutilization, replicas, last erzeugen |
