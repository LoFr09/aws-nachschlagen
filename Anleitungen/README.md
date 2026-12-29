[Startseite](../README.md) · [Policys](../Policy/INDEX.md)

# Alle Anleitungen

Mit Ctrl+F nach einem Stichwort suchen. Klick auf den Dienst öffnet seine eigene Seite.

Mit KI-Unterstützung (Claude) erstellt. Die Anleitungen sind nicht Schritt für Schritt in AWS nachgespielt, und Menünamen in der Konsole können abweichen.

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
| [EC2 einfach erklärt](ec2/einfach-erklaert.md) | ec2, ebs, einfach erklärt, überblick, server, instanz, festplatte, welcher weg, unbekannte aufgabe |
| [Eigenes AMI aus einer Instanz erstellen und davon starten](ec2/ami-aus-instanz-erstellen.md) | ami, image, golden image, create-image, eigenes abbild, no-reboot, deregister, snapshot, owners self, vorlage, launch template ami |
| [Elastic IP anlegen und einer Instanz zuweisen](ec2/elastic-ip-zuweisen.md) | elastic ip, eip, feste ip, statische ip, allocate-address, associate-address, release-address, öffentliche ip bleibt, kosten |
| [IMDSv2: Metadaten mit Token abfragen (Instance-ID, AZ, IP)](ec2/imdsv2-metadaten-mit-token-abfragen.md) | imdsv2, imds, instance metadata, metadaten, token, put, 169.254.169.254, instance-id, http-tokens required, 401 unauthorized, curl, hop limit |
| [Status Checks lesen und Instanz automatisch wiederherstellen](ec2/instanz-mit-status-checks-und-auto-recovery.md) | status check, system status, instance status, StatusCheckFailed_System, auto recovery, recover, ec2:recover, impaired, cloudwatch alarm, selbstheilung, einzelne instanz |
| [Instanztyp einer EC2-Instanz ändern](ec2/instanztyp-aendern.md) | instanztyp ändern, resize, change instance type, vertikal skalieren, t3.micro, t3.small, stop start, modify-instance-attribute, architektur, x86_64, arm64 |
| [Key Pair anlegen, importieren und löschen](ec2/key-pair-anlegen.md) | key pair, schlüsselpaar, ssh key, pem, ppk, rsa, ed25519, create-key-pair, import-key-pair, private key, chmod 400 |
| [Launch Template für einen Webserver anlegen und neue Version erstellen](ec2/launch-template-anlegen.md) | launch template, startvorlage, version, default version, $latest, user data base64, auto scaling, security group im template, imdsv2, create-launch-template |
| [Security Group für einen Webserver ohne SSH anlegen](ec2/security-group-webserver-ohne-ssh.md) | security group, sg, port 80, port 443, kein ssh, port 22, inbound, eingehend, firewall, source group, alb, webserver |
| [Instanz gegen Löschen und Stoppen schützen](ec2/termination-protection-und-stop-schutz.md) | termination protection, stop protection, löschschutz, stoppschutz, disableApiTermination, disableApiStop, instanz lässt sich nicht löschen |
| [User Data läuft nicht: Fehler im Startskript finden](ec2/user-data-fehler-finden.md) | user data, benutzerdaten, startskript, cloud-init, cloud-init-output.log, cloud-init status, skript läuft nicht, get-console-output, system log, dnf fehlgeschlagen, base64 |
| [Webserver im privaten Subnetz ohne Internet (Python statt httpd)](ec2/webserver-im-privaten-subnetz-ohne-internet.md) | privates subnetz, private subnet, kein internet, ohne nat, ohne öffentliche ip, user data, python, http.server, httpd fehlt, dnf scheitert, curl error 28, timeout, unable to find a match, systemd, get-console-output, systemlog, nur aus der vpc erreichbar |
| [Webserver mit User Data starten, der seine Instance-ID zeigt](ec2/webserver-mit-user-data-und-imdsv2.md) | ec2, run-instances, user data, benutzerdaten, webserver, apache, httpd, dnf, amazon linux 2023, instance-id, imdsv2, kein key pair, öffentliche ip, startseite |
| [Windows-Instanz starten und mit RDP verbinden](ec2/windows-instanz-mit-rdp.md) | windows server, rdp, remote desktop, port 3389, administrator passwort, get-password-data, key pair rsa, mstsc, remmina, decrypt password |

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
| [Auto Scaling einfach erklärt](auto-scaling/einfach-erklaert.md) | auto scaling, asg, einfach erklärt, überblick, skalieren, welche skalierung, mehr server, unbekannte aufgabe |
| [Auto Scaling Group mit Launch Template hinter einem ALB](auto-scaling/asg-mit-launch-template-hinter-alb.md) | auto scaling group, asg, launch template, alb, target group, min max desired, zwei az, health check type elb, grace period, gruppenmetriken, enable-metrics-collection, selbstheilung |
| [Auto Scaling Group ohne Load Balancer](auto-scaling/asg-ohne-load-balancer.md) | auto scaling group, asg, ohne load balancer, worker, selbstheilung, feste anzahl, health check ec2, create-auto-scaling-group, launch template, min max desired |
| [Mail, wenn die Auto Scaling Group Instanzen startet oder beendet](auto-scaling/benachrichtigung-bei-skalierung.md) | benachrichtigung, notification, sns, mail, EC2_INSTANCE_LAUNCH, EC2_INSTANCE_TERMINATE, EC2_INSTANCE_LAUNCH_ERROR, activity notifications, put-notification-configuration |
| [ELB Health Check in der Auto Scaling Group einschalten](auto-scaling/elb-health-check-einschalten.md) | health check type, elb health check, health-check-type ELB, grace period, unhealthy instanz ersetzen, webserver abgestürzt, selbstheilung |
| [Fehlersuche: Auto Scaling Group startet keine Instanzen](auto-scaling/fehlersuche-instanzen-starten-nicht.md) | instanz startet nicht, launch failed, activity history, describe-scaling-activities, StatusMessage, insufficient capacity, security group does not exist, Client.InternalError, You are not authorized to use launch template, suspended processes |
| [Instance Refresh: laufende Instanzen auf neue Launch-Template-Version bringen](auto-scaling/instance-refresh.md) | instance refresh, rolling update, neue version, launch template version, start-instance-refresh, min healthy percentage, instance warmup, skip matching, rollback, instanzen ersetzen |
| [Instanz vor Scale-in schützen oder auf Standby setzen](auto-scaling/instanz-schutz-und-standby.md) | scale-in protection, instance protection, standby, enter-standby, exit-standby, wartung, instanz aus gruppe nehmen, set-instance-protection, ProtectedFromScaleIn |
| [Auto Scaling Group auf andere Launch-Template-Version stellen](auto-scaling/launch-template-version-wechseln.md) | launch template version, $Latest, $Default, neue version, version wechseln, zurück zur alten version, rollback, update-auto-scaling-group, modify-launch-template |
| [Lifecycle Hook: Instanz erst nach fertigem Setup in Betrieb nehmen](auto-scaling/lifecycle-hook-beim-starten.md) | lifecycle hook, EC2_INSTANCE_LAUNCHING, Pending:Wait, complete-lifecycle-action, heartbeat timeout, CONTINUE, ABANDON, user data, put-lifecycle-hook, bootstrap |
| [Auto Scaling Group mit mehreren Instanztypen und Spot](auto-scaling/mixed-instances-mit-spot.md) | mixed instances policy, spot instanzen, on-demand, kosten sparen, OnDemandBaseCapacity, OnDemandPercentageAboveBaseCapacity, price-capacity-optimized, capacity rebalancing, AWSServiceRoleForEC2Spot |
| [Skalierung mit künstlicher CPU-Last testen](auto-scaling/skalierung-mit-last-testen.md) | lasttest, cpu last, stress, yes, scale out testen, scale in, run command, scaling activities, cpuutilization, detailed monitoring, skaliert nicht |
| [Skalieren nach Anfragen pro Instanz (ALBRequestCountPerTarget)](auto-scaling/skalierung-nach-anfragen-pro-ziel.md) | ALBRequestCountPerTarget, request count per target, anfragen pro ziel, target tracking, ResourceLabel, load balancer, scaling policy |
| [Worker nach Länge der SQS-Queue skalieren](auto-scaling/skalierung-nach-queue-laenge.md) | sqs, queue länge, backlog per instance, worker skalieren, ApproximateNumberOfMessagesVisible, GroupInServiceInstances, metric math, customized metric, target tracking |
| [Step Scaling mit eigenen CloudWatch-Alarmen](auto-scaling/step-scaling-mit-alarm.md) | step scaling, stufenweise skalieren, scaling policy, cloudwatch alarm, StepScaling, step adjustments, MetricIntervalLowerBound, execute-policy, scale out, scale in |
| [Target Tracking Scaling Policy auf CPU-Auslastung](auto-scaling/target-tracking-cpu.md) | target tracking, scaling policy, skalierungsrichtlinie, cpu, ASGAverageCPUUtilization, zielwert 50, put-scaling-policy, alarmhigh, alarmlow, scale out, scale in, cloudwatch alarm |
| [Warm Pool: vorbereitete Instanzen für schnelles Hochskalieren](auto-scaling/warm-pool.md) | warm pool, vorgewärmte instanzen, Warmed:Stopped, Warmed:Pending:Wait, put-warm-pool, langer start, bootzeit, lifecycle hook, reuse on scale in, hibernated |

## [Elastic Load Balancing](elb/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Zwei Anwendungen hinter einem Load Balancer (nach Pfad)](elb/aufgaben/zwei-anwendungen-ein-load-balancer.md) | pfadbasiert, path based routing, listener rule, listener-regel, /api/*, zwei target groups, priorität, fixed response, host header |
| [Load Balancer einfach erklärt](elb/einfach-erklaert.md) | elb, load balancer, alb, nlb, einfach erklärt, überblick, welcher load balancer, unbekannte aufgabe |
| [Access Logs des ALB nach S3 schreiben](elb/access-logs-nach-s3.md) | access logs, zugriffsprotokoll, s3, bucket policy, logdelivery.elasticloadbalancing.amazonaws.com, access_logs.s3.enabled, Access Denied for bucket, ELBAccessLogTestFile |
| [Application Load Balancer mit Target Group und HTTP-Listener anlegen](elb/alb-mit-target-group-anlegen.md) | alb, application load balancer, target group, zielgruppe, listener, port 80, health check, internet-facing, zwei az, register-targets, dns name, lastverteilung |
| [Deregistration Delay einstellen (Connection Draining)](elb/deregistration-delay-einstellen.md) | deregistration delay, connection draining, draining, ziel entfernen dauert, deployment langsam, 300 sekunden, deregistration_delay.timeout_seconds, unused |
| [Fehlersuche: ALB meldet 502, 503 oder 504](elb/fehlersuche-502-503-504.md) | 502 bad gateway, 503 service unavailable, 504 gateway timeout, alb fehler, target health, idle timeout, HTTPCode_ELB_5XX_Count, HTTPCode_Target_5XX_Count, Target.Timeout |
| [ALB: feste Antwort und Umleitung ohne Server](elb/feste-antwort-und-umleitung.md) | fixed-response, feste antwort, wartungsseite, 503, redirect, umleitung, 301, 302, pfad sperren, 403, listener rule |
| [Blue/Green mit gewichteten Target Groups](elb/gewichtete-target-groups-blue-green.md) | blue green deployment, canary, weighted target groups, gewichtung, forward config, neue version ausrollen, rollback, modify-listener, AWSALBTG |
| [Health Check der Target Group einstellen und unhealthy Ziele finden](elb/health-check-einstellen-und-fehler-finden.md) | health check, unhealthy, healthy, target health, describe-target-health, matcher, 403, 502, 503, timeout, reason code, health check path, target.timeout, responsecodemismatch |
| [ALB: Anfragen nach Hostname verteilen](elb/host-regeln-anlegen.md) | host-header, host regel, host based routing, subdomain, mehrere domains, ein load balancer, listener rule, create-rule, wildcard |
| [HTTPS-Listener mit ACM-Zertifikat und Umleitung von HTTP auf HTTPS](elb/https-listener-mit-acm-und-umleitung.md) | https, port 443, acm, zertifikat, certificate, tls, ssl, redirect, umleitung, http auf https, 301, dns validierung, cname, route 53, ssl policy, selbstsigniert |
| [Internen Application Load Balancer anlegen](elb/interner-load-balancer.md) | internal load balancer, interner alb, scheme internal, private subnetze, backend, app tier, mehrschichtige architektur, nicht aus dem internet erreichbar |
| [Lambda-Funktion als Ziel hinter dem ALB](elb/lambda-als-ziel.md) | lambda target group, target-type lambda, alb lambda, add-permission, elasticloadbalancing.amazonaws.com, 502 bad gateway, statusCode, isBase64Encoded, serverless |
| [Mehrere Zertifikate auf einem HTTPS-Listener (SNI)](elb/mehrere-zertifikate-mit-sni.md) | sni, mehrere zertifikate, mehrere domains, https, acm, add-listener-certificates, zertifikatswarnung, NET::ERR_CERT_COMMON_NAME_INVALID, server name indication |
| [Network Load Balancer für TCP anlegen](elb/network-load-balancer-tcp.md) | network load balancer, nlb, tcp, layer 4, feste ip, elastic ip, cross-zone, client ip, create-load-balancer type network, target group tcp |
| [ALB: Anfragen nach Pfad verteilen](elb/pfad-regeln-anlegen.md) | path-pattern, pfad regel, path based routing, listener rule, create-rule, priority, url rewrite, /api, PriorityInUse, 404 |
| [Sticky Sessions beim ALB einschalten](elb/sticky-sessions.md) | sticky sessions, session affinity, stickiness, cookie, AWSALB, lb_cookie, app_cookie, login verloren, warenkorb weg, modify-target-group-attributes |

## [Lambda](lambda/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Defekte Lambda-Funktion: S3-Dateien werden nicht aufgelistet](lambda/aufgaben/funktion-kann-bucket-nicht-lesen.md) | troubleshooting, fehlersuche, lambda, s3, listbucket, getobject, accessdenied, umgebungsvariable, bucket_name, timeout, handler, logs, statuscode 500 |
| Aufgabe: [Lambda holt Kontakte aus einer API und macht Text daraus](lambda/aufgaben/kontakte-aus-api-formatieren.md) | lambda, python, api, urllib, json, 404, text formatieren, liste, übung code schreiben |
| Aufgabe: [Lambda baut aus einer Bestellung eine Quittung](lambda/aufgaben/quittung-aus-bestellung-bauen.md) | lambda, python, event, liste, schleife, summe, rabatt, text formatieren, übung code schreiben, ohne api |
| [Lambda einfach erklärt](lambda/einfach-erklaert.md) | lambda, serverless, einfach erklärt, überblick, welcher trigger, welche einstellung, funktion ohne server, unbekannte aufgabe |
| [Lambda-Code ändern und neu deployen](lambda/code-aendern-und-deployen.md) | lambda, code ändern, deploy, update function code, zip, neu hochladen, timeout, memory, handler ändern, function updated, konfiguration |
| [Lambda-Code selber schreiben, ohne Vorwissen (Python-Baukasten)](lambda/code-selber-schreiben.md) | lambda, python, code schreiben, baukasten, event, return, api abfragen, urllib, urlopen, json, 404, httperror, replace, join, f-string, liste, schleife, handler, syntaxerror, text formatieren |
| [Lambda-Funktion aus einem Container-Image](lambda/container-image-als-funktion.md) | lambda, container image, docker, ecr, package-type image, ImageUri, dockerfile, public.ecr.aws/lambda/python, provenance, InvalidParameterValueException, image manifest not supported |
| [Fehlgeschlagene asynchrone Aufrufe auffangen (Destination oder DLQ)](lambda/destinations-und-dlq-bei-async.md) | lambda, destination, on failure, on success, dead-letter queue, dlq, asynchron, invocation-type event, retry, put-function-event-invoke-config, sqs:SendMessage, RetriesExhausted, DestinationDeliveryFailures |
| [Lambda bei Änderungen in einer DynamoDB-Tabelle auslösen](lambda/dynamodb-streams-trigger.md) | lambda, dynamodb streams, trigger, event source mapping, AWSLambdaDynamoDBExecutionRole, NEW_AND_OLD_IMAGES, TRIM_HORIZON, LATEST, insert, modify, remove, GetRecords, batchItemFailures |
| [Lambda über eine Function URL erreichbar machen](lambda/function-url.md) | lambda, function url, url, https, öffentlich, auth type, NONE, AWS_IAM, InvokeFunctionUrl, cors, curl, 403 forbidden, ohne api gateway |
| [Lambda-Funktion in Python mit eigener Ausführungsrolle erstellen](lambda/funktion-mit-eigener-rolle-erstellen.md) | lambda, funktion erstellen, create function, python, execution role, ausführungsrolle, trust policy, zip, deployment, handler, lambda_function, AWSLambdaBasicExecutionRole |
| [Lambda-Funktion in eine VPC hängen](lambda/lambda-in-vpc.md) | lambda, vpc, private subnetze, security group, vpc-config, AWSLambdaVPCAccessExecutionRole, eni, rds aus lambda, nat gateway, internetzugriff, vpc endpoint, timeout |
| [Python-Paket als Layer bereitstellen](lambda/layer-mit-python-paket.md) | lambda, layer, pip, requests, python paket, bibliothek, abhängigkeit, create-layer, publish-layer-version, no module named, Runtime.ImportModuleError, /opt/python |
| [Reserved und Provisioned Concurrency setzen](lambda/reserved-und-provisioned-concurrency.md) | lambda, concurrency, reserved concurrency, provisioned concurrency, throttling, TooManyRequestsException, Rate Exceeded, 429, cold start, kaltstart, gleichzeitige aufrufe, UnreservedConcurrentExecution |
| [Lambda bei S3-Upload starten (S3-Trigger)](lambda/s3-trigger.md) | lambda, s3 trigger, s3 event, upload, objectcreated, event notification, bucket notification, add-permission, resource-based policy, prefix, suffix, unquote_plus |
| [Lambda verarbeitet Nachrichten aus einer SQS-Queue (SQS-Trigger)](lambda/sqs-trigger.md) | lambda, sqs trigger, event source mapping, queue, batch size, visibility timeout, AWSLambdaSQSQueueExecutionRole, worker, nachrichten verarbeiten, ReportBatchItemFailures |
| [Lambda mit Test-Event aufrufen und Logs prüfen](lambda/test-event-und-logs-pruefen.md) | lambda, test event, testen, invoke, payload, logs, cloudwatch logs, log group, /aws/lambda, fehler finden, logs tail, accessdenied |
| [Timeout und Speicher einstellen](lambda/timeout-und-speicher-einstellen.md) | lambda, timeout, memory, speicher, memory-size, task timed out, Runtime.OutOfMemory, signal killed, max memory used, report zeile, langsam, cpu, 128 mb |
| [Umgebungsvariablen einer Lambda-Funktion setzen](lambda/umgebungsvariablen-setzen.md) | lambda, umgebungsvariablen, environment variables, env, os.environ, konfiguration, tabellenname, bucketname, update function configuration, variables |
| [Version veröffentlichen und Alias darauf zeigen lassen](lambda/versionen-und-alias.md) | lambda, version, alias, publish-version, create-alias, update-alias, $LATEST, qualifier, weighted alias, routing-config, canary, rollback, traffic aufteilen |
| [Lambda nach Zeitplan starten (EventBridge)](lambda/zeitplan-mit-eventbridge.md) | lambda, zeitplan, schedule, cron, rate, eventbridge trigger, cloudwatch events, regelmässig, täglich, alle 5 minuten, add trigger |

## [ECS (Fargate)](ecs/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Passwort sicher in einen Container geben](ecs/aufgaben/passwort-sicher-in-den-container.md) | secrets, valuefrom, secrets manager, parameter store, umgebungsvariable, execution role, getsecretvalue, resourceinitializationerror, kein klartext |
| Aufgabe: [Container-Service mit zwei Tasks hinter einem Load Balancer](ecs/aufgaben/zwei-tasks-hinter-load-balancer.md) | fargate, service, zwei tasks, desired count 2, alb, target group ip, zwei az, hochverfügbar, whoami, health check 404 |
| [ECS einfach erklärt](ecs/einfach-erklaert.md) | ecs, fargate, container, einfach erklärt, überblick, cluster, service, task, task definition, unbekannte aufgabe |
| [Cluster und Task Definition für Fargate anlegen (Execution Role, Logs, Port Mapping)](ecs/cluster-und-task-definition-fargate.md) | ecs, fargate, cluster, task definition, taskdefinition, execution role, ecsTaskExecutionRole, awslogs, cloudwatch logs, port mapping, containerport, awsvpc, cpu, memory, register-task-definition |
| [Fehlerhaftes Deployment automatisch zurückrollen (Circuit Breaker)](ecs/deployment-circuit-breaker-rollback.md) | ecs, deployment circuit breaker, rollback, automatisch zurückrollen, rolloutState, FAILED, ROLLBACK_SUCCESSFUL, deploymentConfiguration, rolling update, kaputtes image |
| [ECS Exec: Shell in einem laufenden Fargate-Container öffnen](ecs/ecs-exec-shell-im-container.md) | ecs exec, execute-command, enable-execute-command, shell im container, ssm, session manager plugin, ssmmessages, task role, debuggen, ExecuteCommandAgent, /bin/sh |
| [EFS-Volume in einen Fargate-Task einbinden](ecs/efs-volume-einbinden.md) | ecs, fargate, efs, volume, mountpoints, efsVolumeConfiguration, mount target, nfs, port 2049, persistente daten, gemeinsamer speicher, ResourceInitializationError, failed to invoke EFS utils |
| [Einmaligen Task starten (run-task)](ecs/einmaligen-task-starten.md) | ecs, fargate, run-task, standalone task, einmaliger task, job, batch, migration, command override, overrides, exit code, tasks-stopped |
| [Service auf Fargate Spot laufen lassen](ecs/fargate-spot-verwenden.md) | ecs, fargate spot, FARGATE_SPOT, capacity provider, capacity provider strategy, base, weight, kosten sparen, SpotInterruption, Your Spot Task was interrupted, stopTimeout |
| [Fehlersuche: Tasks starten und stoppen sofort wieder](ecs/fehlersuche-tasks-stoppen-sofort.md) | ecs, fargate, task stoppt, stopped task, stoppedreason, stopcode, CannotPullContainerError, ResourceInitializationError, essential container exited, exit code, health check, unhealthy, service events, fehlersuche, troubleshooting |
| [Task nach Zeitplan starten (EventBridge Scheduler)](ecs/geplanter-task-mit-eventbridge.md) | ecs, geplanter task, scheduled task, cron, eventbridge scheduler, run-task, zeitplan, create-schedule, scheduler.amazonaws.com, iam:PassRole, zeitzone |
| [Health Check im Container einrichten](ecs/health-check-im-container.md) | ecs, health check, healthcheck, container health, HEALTHY, UNHEALTHY, UNKNOWN, CMD-SHELL, startPeriod, interval, retries, Task failed container health checks, wget, curl |
| [Neues Image in einen laufenden Service ausrollen](ecs/neues-image-ausrollen.md) | ecs, deployment, neues image, update-service, neue revision, task definition revision, rolling update, force-new-deployment, v2, rollout, image tauschen, ausrollen |
| [Service Auto Scaling auf CPU einrichten (Target Tracking)](ecs/service-auto-scaling-cpu.md) | ecs, service auto scaling, application auto scaling, target tracking, cpu, ECSServiceAverageCPUUtilization, desiredcount, min max, skalieren, register-scalable-target, put-scaling-policy |
| [Service Connect: ein Service ruft den anderen per Name auf](ecs/service-connect-zwischen-services.md) | ecs, service connect, service discovery, namespace, cloud map, clientAliases, portName, dnsName, microservices, interner aufruf, bad address, could not resolve host |
| [Service mit 2 Tasks in 2 AZ hinter einem ALB (Target Type ip)](ecs/service-hinter-alb-zwei-az.md) | ecs, fargate, service, create-service, desired count, application load balancer, alb, target group, target type ip, awsvpc, security group, assign public ip, zwei az, multi az, listener |
| [Fargate-Task im privaten Subnetz ohne NAT (VPC Endpoints)](ecs/task-im-privaten-subnetz-mit-endpoints.md) | ecs, fargate, privates subnetz, ohne internet, ohne nat, vpc endpoint, ecr.api, ecr.dkr, logs, s3 gateway endpoint, CannotPullContainerError, ResourceInitializationError, assignPublicIp DISABLED |
| [Task Role: Container darf auf AWS-Dienste zugreifen](ecs/task-role-fuer-aws-zugriff.md) | ecs, fargate, task role, taskRoleArn, execution role, AccessDenied, Unable to locate credentials, ecs-tasks.amazonaws.com, s3 aus container, iam:PassRole |

## [ECR](ecr/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Image von Docker Hub über ECR holen (Pull-Through-Cache)](ecr/aufgaben/docker-hub-pull-through-cache.md) | pull through cache, docker hub, registry-1.docker.io, ecr-pullthroughcache, access token, secret, batchimportupstreamimage, createrepository, rate limit, traefik whoami |
| [ECR einfach erklärt](ecr/einfach-erklaert.md) | ecr, registry, docker, image, einfach erklärt, überblick, repository, tag, push, pull, unbekannte aufgabe |
| [Enhanced Scanning mit Amazon Inspector einschalten](ecr/enhanced-scanning-mit-inspector.md) | ecr, enhanced scanning, inspector, schwachstellen, vulnerability, cve, continuous scan, scan on push, SCAN_ELIGIBILITY_EXPIRED, put-registry-scanning-configuration |
| [Fehlersuche: docker push oder pull mit ECR geht nicht](ecr/fehlersuche-push-und-pull.md) | ecr, no basic auth credentials, 403 forbidden, denied, name unknown, repository does not exist, not found, pull access denied, token expired, timeout, CannotPullContainerError, ImageTagAlreadyExistsException, exec format error |
| [Image aus Docker Hub oder anderer Registry nach ECR kopieren](ecr/image-aus-anderer-registry-kopieren.md) | ecr, image kopieren, docker hub, public ecr, docker tag, docker push, imagetools create, crane, toomanyrequests, rate limit, exec format error, mirror |
| [Images von Hand löschen](ecr/image-loeschen-und-aufraeumen.md) | ecr, image löschen, batch-delete-image, untagged, tag entfernen, digest, delete-repository, RepositoryNotEmptyException, speicher aufräumen |
| [Image per Digest statt per Tag verwenden](ecr/image-per-digest-verwenden.md) | ecr, digest, sha256, image pinnen, tag kann sich ändern, imageDigest, docker pull digest, task definition, reproduzierbar |
| [Image-Tags unveränderlich machen (Tag Immutability)](ecr/image-tags-unveraenderlich.md) | ecr, tag immutability, immutable, mutable, tags überschreiben verhindern, ImageTagAlreadyExistsException, put-image-tag-mutability, IMMUTABLE_WITH_EXCLUSION, latest |
| [Lifecycle Policy setzen, damit alte Images automatisch gelöscht werden](ecr/lifecycle-policy-setzen.md) | ecr, lifecycle policy, lebenszyklus, alte images löschen, untagged, expire, imagecountmorethan, sinceimagepushed, rulepriority, aufräumen, cleanup |
| [Image für x86 und ARM unter einem Tag pushen](ecr/multi-arch-image-pushen.md) | ecr, multi-arch, multi-platform, arm64, amd64, graviton, buildx, manifest list, image index, exec format error |
| [Images automatisch in eine andere Region kopieren](ecr/replikation-in-andere-region.md) | ecr, replication, replikation, cross-region, cross-account, andere region, disaster recovery, put-replication-configuration, repositoryFilters, PREFIX_MATCH |
| [Repository mit Scan on push anlegen und Image bauen, taggen, pushen](ecr/repository-anlegen-image-pushen.md) | ecr, repository, docker push, image hochladen, tag, scan on push, tag immutability, get-login-password, docker login, registry, dockerfile, build |
| [Repository beim Push automatisch anlegen (Creation Template)](ecr/repository-creation-template.md) | ecr, repository creation template, create on push, CREATE_ON_PUSH, repository automatisch anlegen, vorlage, name unknown, repository does not exist, prefix, ROOT |
| [Anderes Konto darf Images ziehen (Repository Policy)](ecr/repository-policy-fuer-anderes-konto.md) | ecr, repository policy, cross-account, anderes konto, set-repository-policy, pull access denied, 403 forbidden, not authorized to perform ecr:BatchGetImage |
| [Scan-Ergebnis eines Images ansehen](ecr/scan-ergebnis-ansehen.md) | ecr, image scan, scan on push, schwachstellen, vulnerabilities, cve, findings, severity, critical, high, basic scanning, describe-image-scan-findings |
| [Repository mit eigenem KMS-Key verschlüsseln](ecr/verschluesselung-mit-kms.md) | ecr, kms, verschlüsselung, encryption at rest, customer managed key, encryptionConfiguration, encryptionType, AES256, alias/aws/ecr, KmsException |
| [ECR privat erreichen und einschränken (VPC Endpoints mit Policy)](ecr/zugriff-ueber-vpc-endpoints.md) | ecr, vpc endpoint, privatelink, ecr.api, ecr.dkr, s3 gateway, starport-layer-bucket, endpoint policy, docker pull timeout, private dns, conflicting DNS domain, ohne internet |

## [VPC](vpc/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [VPC planen, wenn nur die Anzahl Hosts gegeben ist](vpc/aufgaben/subnetze-nach-anzahl-hosts.md) | cidr berechnen, subnetting, subnetzmaske, anzahl hosts, nutzbare adressen, 5 reservierte, /26, /25, /24, main route table, haupt-routing-tabelle, network acl, http https |
| [VPC einfach erklärt](vpc/einfach-erklaert.md) | vpc, netzwerk, einfach erklärt, überblick, subnetz, firewall, was nehme ich, vpn, unbekannte aufgabe |
| [Bastion Host einrichten (SSH-Sprung in private Subnetze)](vpc/bastion-host-einrichten.md) | vpc, bastion, bastion host, jump host, sprungserver, ssh, proxyjump, privates subnetz, private instanz, key pair, security group, port 22, permission denied publickey, connection timed out |
| [DNS-Einstellungen der VPC und DHCP Option Set](vpc/dns-einstellungen-und-dhcp-options.md) | vpc, dns, enablednssupport, enablednshostnames, dns hostnames, dns resolution, dhcp, dhcp option set, domain-name, domain-name-servers, amazonprovideddns, resolv.conf, suchdomain, ntp, associate-dhcp-options |
| [Eigene VPC mit öffentlichen und privaten Subnetzen über zwei AZ anlegen](vpc/eigene-vpc-mit-subnetzen-anlegen.md) | vpc, eigene vpc, subnet, subnetz, public subnet, private subnet, internet gateway, igw, route table, routing, availability zone, az, dns hostnames, map public ip, 0.0.0.0/0 |
| [Fehlersuche: Instanz nicht erreichbar (Prüfreihenfolge)](vpc/fehlersuche-instanz-nicht-erreichbar.md) | fehlersuche, troubleshooting, nicht erreichbar, timeout, connection refused, verbindung verweigert, 403, security group, nacl, route table, internet gateway, öffentliche ip, ssm offline, reachability analyzer |
| [VPC Flow Logs in eine CloudWatch Log Group schreiben](vpc/flow-logs-aktivieren.md) | flow logs, flow log, vpc flow logs, netzwerk-logs, cloudwatch logs, log group, reject, accept, traffic type, iam rolle, vpc-flow-logs.amazonaws.com, fehlersuche netzwerk |
| [IPv6 in der VPC einschalten, privat mit Egress-only Internet Gateway](vpc/ipv6-aktivieren-mit-egress-only-gateway.md) | vpc, ipv6, dual stack, egress-only internet gateway, eigw, ::/0, /56, /64, ipv6 cidr, privates subnetz ipv6, create-egress-only-internet-gateway, associate-vpc-cidr-block, there are existing ipv6 routes |
| [Managed Prefix List in Security Group und Route Table verwenden](vpc/managed-prefix-list-verwenden.md) | vpc, prefix list, managed prefix list, pl-, ip-liste, security group, cloudfront origin-facing, com.amazonaws.global.cloudfront.origin-facing, max entries, rulespersecuritygrouplimitexceeded, create-managed-prefix-list |
| [NAT-Instanz statt NAT Gateway](vpc/nat-gateway-ersetzen-mit-nat-instanz.md) | vpc, nat, nat instance, nat-instanz, nat gateway ersetzen, source destination check, sourcedestcheck, iptables, masquerade, ip_forward, privates subnetz, internet, kosten sparen, modify-instance-attribute, replace-route |
| [NAT Gateway für private Subnetze einrichten](vpc/nat-gateway-fuer-private-subnetze.md) | nat gateway, nat, private subnet, privates subnetz, elastic ip, eip, route table, 0.0.0.0/0, ausgehend internet, outbound, ssm agent, dnf install, available |
| [Network ACL für ein Subnetz anlegen](vpc/network-acl-anlegen.md) | network acl, nacl, acl, subnetz firewall, stateless, ephemeral ports, rule number, deny, allow, inbound, outbound, 1024-65535, ip sperren |
| [Reachability Analyzer: finden, was die Verbindung blockiert](vpc/reachability-analyzer-verwenden.md) | vpc, reachability analyzer, network insights, erreichbarkeit, verbindung prüfen, security group blockiert, route fehlt, nacl, eni_sg_rules_mismatch, no_route_to_destination, subnet_acl_restriction, start-network-insights-analysis |
| [Security Groups für Web- und Datenbankschicht, mit Verweis auf andere Security Group](vpc/security-groups-mit-sg-referenz.md) | security group, sg, firewall, inbound rule, eingehend, source security group, sg referenz, sg-chaining, alb sg, web sg, db sg, port 80, port 443, port 3306, port 5432, least privilege |
| [Zwei VPCs mit einem Transit Gateway verbinden](vpc/transit-gateway-zwei-vpcs.md) | vpc, transit gateway, tgw, attachment, vpc verbinden, hub, route table, propagation, association, tgw-attach, incorrectstate, create-transit-gateway, create-transit-gateway-vpc-attachment |
| [VPC Endpoints: Gateway Endpoint für S3 und Interface Endpoints für Session Manager](vpc/vpc-endpoints-s3-und-ssm.md) | vpc endpoint, gateway endpoint, interface endpoint, privatelink, s3 endpoint, ssm, ssmmessages, ec2messages, session manager, private dns, ohne internet, kein nat, endpoint sg, port 443 |
| [VPC komplett löschen (richtige Reihenfolge)](vpc/vpc-mit-cli-komplett-loeschen.md) | vpc, löschen, aufräumen, delete-vpc, dependencyviolation, has dependencies and cannot be deleted, netzwerkkarte, eni, subnet, route table, internet gateway, skript, cleanup |
| [Zwei VPCs mit VPC Peering verbinden](vpc/vpc-peering-einrichten.md) | vpc peering, peering connection, pcx, zwei vpcs verbinden, accept, route table, peer vpc, cidr überlappung, nicht transitiv, security group peer, private ip |

## [Route 53](route53/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [DNS-Einträge für eine Domain anlegen (A, CNAME, MX, TXT)](route53/aufgaben/a-cname-mx-txt-eintragen.md) | hosted zone, a record, cname, www, mx, mailserver, priorität, txt, verifizierung, apex, zonenspitze, dig, subdomain |
| Aufgabe: [DNS für eine Bäckerei: eigene Mailserver und Telefon](route53/aufgaben/b-eintraege-unter-einer-subdomain.md) | subdomain, a record, ttl, cname, mx, spf, txt, srv, mailserver, telefon, sip, udp |
| Aufgabe: [DNS für eine Arztpraxis: Mail bei einem Anbieter (SPF, DKIM, DMARC)](route53/aufgaben/c-mail-beim-anbieter-spf-dkim-dmarc.md) | apex, zonenspitze, mx, mailanbieter, spf include, dkim, _domainkey, dmarc, _dmarc, txt, cname, leerer name |
| Aufgabe: [DNS für ein Festival: IPv6, Wildcard, zwei Server und CAA](route53/aufgaben/d-ipv6-wildcard-caa.md) | aaaa, ipv6, wildcard, sternchen, zwei ip adressen, caa, zertifikat, acm, keine mail, null spf, subdomain |
| Aufgabe: [DNS-Fehlersuche beim Velokurier: sieben Fehler finden](route53/aufgaben/e-fehler-in-dns-eintraegen-finden.md) | fehlersuche, cname falsch, mx reihenfolge, spf doppelt, softfail, srv name, ttl, datensatzname, nicht berechtigt |
| [Route 53 einfach erklärt](route53/einfach-erklaert.md) | route53, dns, einfach erklärt, überblick, welcher eintrag, welches routing, hosted zone, unbekannte aufgabe |
| [Alias-Record auf Load Balancer oder CloudFront setzen](route53/alias-auf-alb-oder-cloudfront.md) | route53, alias, alias record, a record alias, alb, load balancer, cloudfront, distribution, zone apex, canonicalhostedzoneid, z2fdtndataqyw2, evaluate target health, cname, dns |
| [DNS-Einträge eintragen, ganz einfach (A, CNAME, MX, TXT, SPF, SRV)](route53/dns-eintraege-verstehen-und-eintragen.md) | route53, dns, a record, cname, mx, txt, spf, srv, datensatzname, datensatz erstellen, subdomain, changeresourcerecordsets, not authorized, nicht berechtigt, mail1, mail2, sip, www |
| [Domain bei einem anderen Registrar: Name Server auf Route 53 umstellen](route53/domain-extern-registriert-nameserver-umstellen.md) | route53, registrar, domain extern, name server, nameserver umstellen, ns, zonendatei importieren, zone file, bind, dnssec, ds record, servfail, dns umzug, whois |
| [Fehlersuche: DNS-Name löst nicht auf](route53/fehlersuche-dns-loest-nicht-auf.md) | route53, fehlersuche, dns, nxdomain, servfail, name or service not known, could not resolve host, falsche ip, alte ip, dig, nslookup, name server, private hosted zone, ttl, cache |
| [Geolocation Routing: Antwort nach Land oder Kontinent](route53/geolocation-routing.md) | route53, geolocation, geo routing, land, kontinent, countrycode, continentcode, default record, schweiz, ch, eu, sprache, test-dns-answer, edns0, noerror ohne antwort |
| [Health Check anlegen und Failover-Routing (Primary/Secondary) einrichten](route53/health-check-und-failover-routing.md) | route53, health check, failover, failover routing, primary, secondary, active-passive, set identifier, healthcheckid, evaluate target health, dns failover, zweite region, ausfallsicherheit, route53_healthchecks |
| [Hosted Zone anlegen und A-Record eintragen (öffentlich und privat)](route53/hosted-zone-und-a-record.md) | route53, route 53, hosted zone, public hosted zone, private hosted zone, a record, a-eintrag, dns, record, ttl, change-resource-record-sets, upsert, name server, ns, vpc dns |
| [Latency Routing: Benutzer zur schnellsten Region](route53/latency-routing.md) | route53, latency, latency routing, latenz, region, schnellste region, multi region, setidentifier, zwei regionen, alb, alias, evaluatetargethealth, invalidchangebatch |
| [Multivalue Answer: mehrere IPs, nur gesunde](route53/multivalue-answer.md) | route53, multivalue, multivalue answer, mehrere ips, health check, dns round robin, lastverteilung ohne load balancer, multivalueanswer, setidentifier, acht records |
| [Private Hosted Zone in mehreren VPCs nutzen](route53/private-hosted-zone-mehrere-vpcs.md) | route53, private hosted zone, privat gehostete zone, mehrere vpcs, vpc verknüpfen, associate-vpc-with-hosted-zone, anderes konto, cross account, create-vpc-association-authorization, notauthorizedexception, interner name, nxdomain |
| [DNS-Abfragen protokollieren (Query Logging)](route53/query-logging-einschalten.md) | route53, query logging, dns log, abfragen protokollieren, cloudwatch logs, us-east-1, resource policy, resolver query logging, vpc dns log, insufficientcloudwatchlogsresourcepolicy, create-query-logging-config |
| [Resolver Endpoints: DNS zwischen VPC und Firmennetz](route53/resolver-endpoint-inbound-outbound.md) | route53, resolver, vpc resolver, inbound endpoint, outbound endpoint, forwarding rule, hybrid dns, on-premises, firmennetz, vpn, weiterleitung, port 53, create-resolver-endpoint, create-resolver-rule |
| [Subdomain an eine eigene Hosted Zone delegieren](route53/subdomain-an-andere-zone-delegieren.md) | route53, subdomain, delegieren, delegation, ns record, name server, eigene zone, anderes konto, dev.example.com, nxdomain, hosted zone, parent zone |
| [TTL vor einem Umzug senken](route53/ttl-vor-umzug-senken.md) | route53, ttl, time to live, umzug, migration, dns cache, neue ip, schnell umschalten, alte ip bleibt, 300, 60, 172800, ns ttl |
| [Weighted Routing: Verkehr nach Prozent aufteilen](route53/weighted-routing.md) | route53, weighted, weighted routing, gewichtet, gewicht, weight, setidentifier, prozent, canary, blue green, neue version testen, lastverteilung dns, invalidchangebatch, change-resource-record-sets |
| [Hosted Zone exportieren und in eine neue Zone kopieren](route53/zone-exportieren-und-kopieren.md) | route53, export, backup, sichern, zone kopieren, zone migrieren, anderes konto, jq, list-resource-record-sets, change-batch, import, zonendatei |

## [CloudFront](cloudfront/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Statische Webseite weltweit und nur über HTTPS ausliefern](cloudfront/aufgaben/webseite-weltweit-mit-https.md) | cloudfront, s3, https erzwingen, redirect http to https, default root object, index.html, kontaktseite, statische webseite, oac, acm, zertifikat, us-east-1 |
| [CloudFront einfach erklärt](cloudfront/einfach-erklaert.md) | cloudfront, cdn, einfach erklärt, überblick, distribution, origin, behavior, was nehme ich, unbekannte aufgabe |
| [Cache Policy anlegen und TTL steuern](cloudfront/cache-policy-und-ttl.md) | cloudfront, cache policy, ttl, min ttl, default ttl, max ttl, cache-control, max-age, x-cache, hit from cloudfront, miss, cache key, query string, cachingoptimized, cachingdisabled |
| [CloudFront Function: URLs umleiten](cloudfront/cloudfront-function-umleitung.md) | cloudfront, cloudfront functions, function, redirect, umleitung, 301, 302, www, viewer request, javascript, cloudfront-js-2.0, publish, functionassociations, functioninuse |
| [Startseite und index.html in Unterordnern](cloudfront/default-root-object-und-unterordner.md) | cloudfront, default root object, index.html, unterordner, subdirectory, accessdenied, 403 auf startseite, ordner, url rewrite, cloudfront function, invaliddefaultrootobject |
| [CloudFront vor einem Application Load Balancer](cloudfront/distribution-vor-alb.md) | cloudfront, alb, load balancer, custom origin, distribution, prefix list, com.amazonaws.global.cloudfront.origin-facing, custom header, x-origin-verify, direkter zugriff sperren, cachingdisabled, allviewer, 502, 504 |
| [Distribution vor privatem S3-Bucket mit OAC](cloudfront/distribution-vor-privatem-s3-mit-oac.md) | cloudfront, distribution, cdn, oac, origin access control, s3 origin, privat, bucket policy, aws:sourcearn, default root object, index.html, cache policy, redirect-to-https, custom error response |
| [Eigene Domain mit ACM-Zertifikat an die Distribution hängen](cloudfront/eigene-domain-mit-acm-zertifikat.md) | cloudfront, eigene domain, custom domain, alternate domain name, cname, alias, acm, zertifikat, us-east-1, sni-only, route 53, alias record, a record, aaaa, Z2FDTNDATAQYW2, https |
| [Eigene Fehlerseiten in CloudFront](cloudfront/eigene-fehlerseiten.md) | cloudfront, fehlerseite, error page, custom error response, 404, 403, 503, accessdenied, error caching minimum ttl, single page app, index.html, customerrorresponses |
| [Fehlersuche: CloudFront meldet 403, 502 oder 504](cloudfront/fehlersuche-403-und-504.md) | cloudfront, 403, 502, 504, accessdenied, access denied, bad gateway, gateway timeout, the request could not be satisfied, error from cloudfront, oac, signed url, nons3origindnserror, fehlersuche |
| [Invalidation auslösen, damit neue Inhalte sichtbar werden](cloudfront/invalidation.md) | cloudfront, invalidation, invalidierung, cache leeren, cache löschen, alte version, neue inhalte, create-invalidation, paths, wildcard, /* |
| [Länder sperren oder erlauben (Geographic Restrictions)](cloudfront/laender-sperren.md) | cloudfront, geo restriction, geoblocking, geographic restrictions, land sperren, whitelist, blacklist, allow list, block list, 403, country, schweiz, ch |
| [Origin Failover mit einer Origin Group](cloudfront/origin-failover-mit-origin-group.md) | cloudfront, origin group, origin failover, zweiter bucket, ausfallsicherheit, primary, secondary, statuscodes, 500, 502, 503, 504, hochverfügbar, zweite region |
| [Sicherheits-Header mit einer Response Headers Policy](cloudfront/response-headers-policy-sicherheit.md) | cloudfront, response headers policy, security headers, hsts, strict-transport-security, content-security-policy, csp, x-frame-options, x-content-type-options, referrer-policy, cors, securityheaderspolicy |
| [Signed URLs mit Key Group](cloudfront/signed-urls-mit-key-group.md) | cloudfront, signed url, signierte url, key group, public key, trusted key group, ablaufzeit, privater download, accessdenied, key-pair-id, aws cloudfront sign, openssl |
| [Standard Logs nach S3 schreiben](cloudfront/standard-logs-nach-s3.md) | cloudfront, access logs, standard logging, standard logging v2, zugriffe protokollieren, s3, log delivery, put-delivery-source, put-delivery-destination, create-delivery, delivery.logs.amazonaws.com, us-east-1 |
| [Zwei Origins: Webseite aus S3, /api/* vom Load Balancer](cloudfront/zwei-origins-mit-behaviors.md) | cloudfront, zwei origins, behavior, cache behavior, path pattern, /api/*, s3 und alb, mehrere ziele, reihenfolge, precedence, pfad, routing |

## [Certificate Manager (ACM)](acm/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [HTTPS ohne eigene Domain: Zertifikat selbst machen und importieren](acm/aufgaben/eigenes-zertifikat-importieren.md) | zertifikat importieren, import certificate, selbstsigniert, self-signed, openssl, pem, private key, https listener, ohne domain, 443 |
| [ACM einfach erklärt](acm/einfach-erklaert.md) | acm, certificate manager, zertifikat, https, einfach erklärt, überblick, was nehme ich, welche region, unbekannte aufgabe |
| [Ablauf aller Zertifikate mit EventBridge melden](acm/ablauf-event-mit-eventbridge-melden.md) | acm, eventbridge, ACM Certificate Approaching Expiration, ACM Certificate Expired, Renewal Action Required, aws.acm, DaysBeforeExpiry, put-account-configuration, sns, mail, ablauf |
| [Ablauf eines Zertifikats mit CloudWatch überwachen](acm/ablauf-ueberwachen-mit-cloudwatch.md) | acm, ablauf, expiry, DaysToExpiry, AWS/CertificateManager, alarm, sns, mail, zertifikat läuft ab, put-metric-alarm, INSUFFICIENT_DATA |
| [CAA-Eintrag prüfen und setzen](acm/caa-eintrag-pruefen-und-setzen.md) | caa, certification authority authorization, issue, issuewild, amazon.com, amazontrust.com, CAA error, one or more domain names have failed validation, dig, zertifikat failed |
| [Fehlersuche: Zertifikat bleibt auf Pending validation](acm/fehlersuche-pending-validation.md) | acm, pending validation, validation timed out, failed, hängt, wartet, cname, ns, delegation, private hosted zone, caa, 72 stunden, create records in route 53 fehlt |
| [Importiertes Zertifikat erneuern](acm/importiertes-zertifikat-erneuern.md) | acm, reimport, import-certificate, importiert, imported, ablauf, erneuern, gleiche arn, openssl, pem, private key, zertifikatskette, chain, fileb |
| [Zertifikat validieren, wenn das DNS nicht bei Route 53 liegt](acm/validierung-mit-cname-in-fremdem-dns.md) | acm, cname, fremder dns, externer provider, registrar, godaddy, infomaniak, cloudflare, dns validierung, export to csv, doppelter domainname, unterstrich, pending validation |
| [Validierung per E-Mail (wird eingestellt) und Wechsel auf DNS](acm/validierung-per-email.md) | acm, email validation, e-mail validierung, eingestellt, deprecated, admin@, postmaster@, wechsel auf dns, update-certificate-options, list-certificate-domain-validations, resend-validation-email, No Available Contacts |
| [Wildcard-Zertifikat mit mehreren Namen](acm/wildcard-zertifikat-mit-mehreren-namen.md) | acm, wildcard, stern, *.example.com, san, subject alternative name, mehrere domains, apex, request-certificate, dns validierung, cname, InvalidChangeBatch |
| [Zertifikat am ALB tauschen](acm/zertifikat-am-alb-tauschen.md) | acm, alb, load balancer, zertifikat wechseln, change default, default certificate, modify-listener, sni, listener certificate, altes zertifikat wird noch ausgeliefert, ohne unterbruch |
| [Zertifikat anfordern und per DNS über Route 53 validieren](acm/zertifikat-anfordern-dns-validierung.md) | acm, certificate manager, zertifikat, certificate, tls, ssl, https, dns validierung, dns validation, cname, route 53, us-east-1, pending validation, issued |
| [Zertifikat finden und anzeigen, wo es verwendet wird](acm/zertifikat-finden-und-verwendung-anzeigen.md) | acm, suchen, liste, InUseBy, in use, verwendung, search-certificates, list-certificates, zertifikat fehlt, alle regionen, unbenutzt, ecdsa wird nicht angezeigt |
| [Zertifikat für CloudFront in us-east-1](acm/zertifikat-fuer-cloudfront-in-us-east-1.md) | acm, cloudfront, us-east-1, n. virginia, zertifikat fehlt in auswahl, falsche region, viewer certificate, custom ssl certificate, InvalidViewerCertificate, zweite region |
| [Zertifikat in API Gateway verwenden und tauschen](acm/zertifikat-in-api-gateway-verwenden.md) | acm, api gateway, custom domain name, regional, edge-optimized, region, zertifikat tauschen, update-domain-name, create-domain-name, tls 1.2, AWSServiceRoleForAPIGateway |
| [Zertifikat löschen, wenn es noch in Verwendung ist](acm/zertifikat-loeschen-trotz-in-use.md) | acm, löschen, ResourceInUseException, in use, InUseBy, delete-certificate, listener, distribution, custom domain, zertifikat lässt sich nicht löschen |
| [Zertifikat mit CloudFormation anlegen](acm/zertifikat-mit-cloudformation-anlegen.md) | acm, cloudformation, AWS::CertificateManager::Certificate, DomainValidationOptions, HostedZoneId, CREATE_IN_PROGRESS, stack hängt, automatisch validieren |

## [API Gateway](api-gateway/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [API zum Speichern, Lesen und Löschen (API Gateway, Lambda, DynamoDB)](api-gateway/aufgaben/crud-api-mit-lambda-und-dynamodb.md) | api, crud, http api, routen, put, get, delete, items, lambda, dynamodb, serverless, routekey, internal server error |
| [API Gateway einfach erklärt](api-gateway/einfach-erklaert.md) | api gateway, api, einfach erklärt, überblick, http api oder rest api, route, stage, welcher schutz, unbekannte aufgabe |
| [Access Logs einschalten](api-gateway/access-logs-einschalten.md) | access log, logging, cloudwatch logs, log group, $context, integrationErrorMessage, cloudwatchRoleArn, CloudWatch Logs role ARN must be set, execution logging, wer hat aufgerufen |
| [Anfrage mit einem Model prüfen (REST API)](api-gateway/anfrage-mit-model-pruefen.md) | request validation, request validator, model, json schema, 400 bad request, Invalid request body, Missing required request parameters, pflichtfeld, eingabe prüfen |
| [API Key und Usage Plan (REST API)](api-gateway/api-key-und-usage-plan.md) | api key, usage plan, x-api-key, quota, throttle, rate, burst, 403 forbidden, 429, Limit Exceeded, apiKeyRequired, kontingent, kunde |
| [CORS einrichten (HTTP API und REST API)](api-gateway/cors-einrichten.md) | cors, Access-Control-Allow-Origin, preflight, options, blocked by cors policy, Cross-Origin Request Blocked, enable cors, mock, gateway response, browser fehler |
| [API Gateway schreibt direkt in SQS](api-gateway/direkt-in-sqs-schreiben.md) | sqs, SQS-SendMessage, first-class integration, ohne lambda, aws service integration, integration-subtype, credentials-arn, queue, entkoppeln, MessageBody |
| [Eigene Domain für eine HTTP API](api-gateway/eigene-domain-mit-zertifikat.md) | custom domain name, eigene domain, api.example.com, api mapping, base path, alias record, regional, zertifikat, disable execute-api endpoint, 403, 404 |
| [Fehlersuche: API gibt 403, 500 oder 502](api-gateway/fehlersuche-403-500-502.md) | 403 forbidden, Missing Authentication Token, 500 internal server error, 502 bad gateway, 504 endpoint request timed out, 401, 404, 429, Malformed Lambda proxy response, add-permission |
| [HTTP API mit Lambda-Integration, Routen GET/POST und CORS](api-gateway/http-api-mit-lambda.md) | api gateway, http api, apigatewayv2, lambda integration, route, GET, POST, cors, $default stage, auto deploy, invoke url, payload format 2.0, routeKey, 403, 500 |
| [API mit IAM schützen (AWS_IAM, SigV4)](api-gateway/iam-authentifizierung.md) | iam authorization, AWS_IAM, sigv4, signieren, execute-api:Invoke, 403 forbidden, Missing Authentication Token, curl aws-sigv4, rolle darf api aufrufen |
| [JWT Authorizer mit Cognito](api-gateway/jwt-authorizer-mit-cognito.md) | jwt, cognito, user pool, app client, access token, bearer, issuer, audience, 401 unauthorized, www-authenticate, invalid_token, login, initiate-auth |
| [Lambda Authorizer für eine HTTP API](api-gateway/lambda-authorizer-http-api.md) | lambda authorizer, custom authorizer, token prüfen, isAuthorized, simple response, authorizer payload format 2.0, 401 unauthorized, 403 forbidden, 500, authorizerResultTtlInSeconds |
| [Mock-Integration: Antwort ohne Backend](api-gateway/mock-integration-ohne-backend.md) | mock, mock integration, ohne lambda, feste antwort, platzhalter, health check, statusCode, mapping template, put-integration-response, integration response |
| [REST API mit Ressource, Methoden GET/POST, Lambda-Proxy und Stage](api-gateway/rest-api-mit-methoden-und-stage.md) | api gateway, rest api, resource, ressource, method, methode, lambda proxy, AWS_PROXY, deployment, stage, prod, invoke url, 502 bad gateway, enable cors, test-invoke-method |
| [Stage-Variablen und Canary Release (REST API)](api-gateway/stage-variablen-und-canary.md) | stage variable, stageVariables, canary, canary release, percentTraffic, stageVariableOverrides, promote canary, schrittweise ausrollen, neue version testen, lambda alias |
| [Throttling einstellen](api-gateway/throttling-einstellen.md) | throttling, rate limit, burst, 429, Too Many Requests, drosseln, begrenzen, ThrottlingRateLimit, ThrottlingBurstLimit, stage, route, überlast |

## [S3](s3/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Gelöschte oder überschriebene Datei zurückholen](s3/aufgaben/geloeschte-datei-wiederherstellen.md) | versioning, versionierung, delete marker, löschmarkierung, wiederherstellen, alte version, versionen anzeigen, versehentlich gelöscht |
| [S3 einfach erklärt](s3/einfach-erklaert.md) | s3, einfach erklärt, überblick, bucket, speicher, dateien ablegen, was nehme ich, unbekannte aufgabe |
| [Bucket mit Versionen leeren und löschen](s3/bucket-mit-versionen-leeren-und-loeschen.md) | s3, bucket löschen, bucket leeren, empty bucket, BucketNotEmpty, versionen löschen, delete marker, versioning, list-object-versions, delete-objects, rb force, multipart |
| [Bucket nur über HTTPS erlauben](s3/bucket-policy-nur-https.md) | s3, bucket policy, https, tls, http verbieten, aws:SecureTransport, encryption in transit, verschlüsselung unterwegs, deny, AccessDenied, put-bucket-policy, s3-bucket-ssl-requests-only |
| [Bucket privat anlegen, Versioning und SSE-KMS einschalten](s3/bucket-privat-versioning-verschluesselung.md) | s3, bucket, privat, block public access, versioning, versionierung, default encryption, sse-kms, kms, bucket key, verschlüsselung, create-bucket |
| [CORS am Bucket einrichten](s3/cors-einrichten.md) | s3, cors, cross-origin, browser, javascript, fetch, upload aus webseite, allowed origins, preflight, options, Access-Control-Allow-Origin, CORS is not enabled for this bucket, This CORS request is not allowed, put-bucket-cors |
| [Event Notification an Lambda oder SQS einrichten](s3/event-notification-lambda-sqs.md) | s3, event notification, ereignis, objectcreated, trigger, lambda, sqs, queue, präfix, suffix, add-permission, queue policy, put-bucket-notification-configuration |
| [Lifecycle-Regel anlegen (Übergang, Ablauf, alte Versionen)](s3/lifecycle-regel.md) | s3, lifecycle, lebenszyklus, transition, glacier, standard-ia, expiration, ablauf, noncurrent version, alte versionen, multipart, präfix, kosten |
| [Object Lock: Dateien gegen Löschen sperren](s3/object-lock-gegen-loeschen.md) | s3, object lock, worm, retention, aufbewahrung, governance, compliance, legal hold, löschschutz, ransomware, unveränderbar, bypass-governance-retention, put-object-lock-configuration, AccessDenied |
| [Nur einen Ordner im Bucket öffentlich lesbar machen](s3/oeffentlicher-lesezugriff-gezielt.md) | s3, öffentlich, public read, public access, block public access, bucket policy, präfix, ordner freigeben, anonym lesen, AccessDenied, 403, BlockPublicPolicy, RestrictPublicBuckets |
| [Ordner mit dem Bucket synchronisieren](s3/ordner-synchronisieren-mit-cli.md) | s3, sync, aws s3 sync, ordner hochladen, ordner herunterladen, abgleichen, spiegeln, backup, delete, dryrun, exclude, include, exact-timestamps |
| [Presigned URL für ein privates Objekt erzeugen](s3/presigned-url.md) | s3, presigned url, presign, vorsigniert, temporärer link, download link, teilen, share, expires-in, ablaufzeit, privat, getobject |
| [Replikation in einen zweiten Bucket einrichten](s3/replikation.md) | s3, replikation, replication, crr, srr, cross-region, zweiter bucket, kopie, replication rule, iam rolle, versioning, replicationstatus, delete marker |
| [Server Access Logs einschalten](s3/server-access-logs.md) | s3, server access logging, access logs, zugriffsprotokoll, wer hat zugegriffen, logging.s3.amazonaws.com, target bucket, put-bucket-logging, InvalidTargetBucketForLogging |
| [Speicherklasse wählen und wechseln](s3/speicherklassen-waehlen-und-wechseln.md) | s3, storage class, speicherklasse, standard-ia, one zone-ia, intelligent-tiering, glacier, deep archive, archiv, restore, wiederherstellen, kosten sparen, InvalidObjectState, restore-object |
| [Static Website Hosting direkt aus S3](s3/static-website-hosting.md) | s3, static website hosting, statische webseite, website endpoint, index document, index.html, error document, öffentlich, public read, bucket policy, block public access, s3-website |
| [Bucket für ein anderes AWS-Konto freigeben](s3/zugriff-aus-anderem-konto.md) | s3, cross-account, anderes konto, fremdes konto, kontoübergreifend, bucket policy, principal, AccessDenied, kms:Decrypt, bucket owner enforced |

## [RDS](rds/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Datenbank entlasten mit einer Read Replica](rds/aufgaben/lesezugriffe-auf-read-replica.md) | read replica, lesereplikat, leselast, nur lesen, replikation, multi-az unterschied, backup retention, replica lag, promote |
| [RDS einfach erklärt](rds/einfach-erklaert.md) | rds, datenbank, einfach erklärt, überblick, multi-az oder read replica, aurora, snapshot, backup, welche datenbank, unbekannte aufgabe |
| [Aurora-Cluster mit Writer und Reader anlegen](rds/aurora-cluster-anlegen.md) | aurora, aurora cluster, aurora postgresql, aurora mysql, serverless v2, acu, writer, reader, cluster endpoint, reader endpoint, failover, db.serverless, create-db-cluster |
| [Automatische Backups und Point-in-Time-Restore](rds/automatische-backups-und-point-in-time-restore.md) | rds, automated backups, automatische sicherung, backup retention period, aufbewahrung, pitr, point-in-time, zeitpunkt wiederherstellen, LatestRestorableTime, restore-db-instance-to-point-in-time |
| [RDS-Datenbank Multi-AZ, privat, Passwort in Secrets Manager](rds/datenbank-multi-az-mit-secrets-manager.md) | rds, create database, postgresql, mysql, multi-az, standby, private subnetze, public access no, manage master credentials, secrets manager, verschlüsselung, kms, db instance, create-db-instance |
| [DB Subnet Group und Security Group für RDS anlegen](rds/db-subnet-group-und-security-group.md) | rds, db subnet group, subnetzgruppe, private subnetze, zwei az, security group, sg-referenz, nur von app-sg, port 5432, port 3306, postgresql, mysql, datenbank netzwerk |
| [Dump in die Datenbank importieren (PostgreSQL und MySQL)](rds/dump-importieren-mysql-postgresql.md) | rds, dump, import, migration, sql datei, pg_dump, psql, pg_restore, mysqldump, mysql, datenbank umziehen, daten laden, createdb, must be owner, access denied super |
| [Multi-AZ-Failover auslösen und Ausfallzeit messen](rds/failover-ausloesen-und-zeit-messen.md) | rds, failover, multi-az, reboot with failover, force-failover, standby, ausfallzeit, downtime messen, events, multi-az instance failover completed, availability zone wechsel, endpoint |
| [Mit IAM statt Passwort an der Datenbank anmelden](rds/iam-authentifizierung-verwenden.md) | rds, iam authentication, iam db auth, ohne passwort, token, rds-db:connect, rds_iam, AWSAuthenticationPlugin, generate-db-auth-token, PAM authentication failed |
| [Datenbank-Logs nach CloudWatch schicken](rds/logs-nach-cloudwatch-exportieren.md) | rds, logs, cloudwatch logs, log exports, postgresql log, slow query log, slowquery, langsame abfragen, error log, enable-log-types, log_min_duration_statement, cloudwatch-logs-export-configuration |
| [Parameter Group anlegen und Werte ändern](rds/parameter-group-anpassen.md) | rds, parameter group, db parameter group, datenbank einstellung, max_connections, log_min_duration_statement, statisch, dynamisch, static, dynamic, pending-reboot, neustart, family, modify-db-parameter-group |
| [RDS Proxy zwischen Lambda und Datenbank](rds/rds-proxy-vor-lambda.md) | rds proxy, lambda, connection pool, verbindungen, too many connections, remaining connection slots, create-db-proxy, register-db-proxy-targets, iam auth, PENDING_PROXY_CAPACITY, rds-db:connect, pg8000 |
| [Manuellen Snapshot erstellen und daraus wiederherstellen](rds/snapshot-und-restore.md) | rds, snapshot, db snapshot, backup, sicherung, restore, wiederherstellen, restore from snapshot, neue instanz, create-db-snapshot, restore-db-instance-from-db-snapshot |
| [Speicher vergrössern und Instanzklasse ändern](rds/speicher-und-instanzklasse-aendern.md) | rds, scale up, instance class, instanzklasse, grösser machen, speicher vergrössern, allocated storage, storage autoscaling, max-allocated-storage, gp3, storage-optimization, storage-full, PendingModifiedValues |
| [Datenbank nur mit TLS erlauben](rds/verbindung-nur-mit-tls.md) | rds, tls, ssl, verschlüsselte verbindung, encryption in transit, rds.force_ssl, require_secure_transport, sslmode, verify-full, global-bundle.pem, zertifikat, no pg_hba.conf entry, error 3159 |
| [Verbindung von EC2 zur RDS-Datenbank testen](rds/verbindung-von-ec2-testen.md) | rds, verbindung testen, connect, ec2, psql, mysql client, endpoint, port 5432, port 3306, secrets manager, get-secret-value, session manager, timeout, security group, verification |
| [Unverschlüsselte Datenbank nachträglich verschlüsseln](rds/verschluesselung-nachtraeglich-einschalten.md) | rds, verschlüsselung, encryption at rest, storage encrypted, kms, unverschlüsselt, nachträglich, snapshot, kms key wechseln, restore-db-instance-from-db-snapshot, aws/rds |

## [DynamoDB](dynamodb/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Bestellungen eines Kunden finden, ohne die ganze Tabelle zu lesen](dynamodb/aufgaben/bestellungen-eines-kunden-finden.md) | query statt scan, gsi, global secondary index, partition key, sort key, bestellungen, kunde, status, begins_with, projection |
| [DynamoDB einfach erklärt](dynamodb/einfach-erklaert.md) | dynamodb, nosql, tabelle, einfach erklärt, überblick, partition key, sort key, query oder scan, welche einstellung, unbekannte aufgabe |
| [Tabelle von Hand sichern und wiederherstellen](dynamodb/backup-on-demand-und-restore.md) | dynamodb, backup, on-demand backup, sicherung, restore, wiederherstellen, create-backup, restore-table-from-backup, TableAlreadyExistsException, BackupInUseException |
| [Viele Items aus einer JSON-Datei schreiben](dynamodb/batch-schreiben-aus-json-datei.md) | dynamodb, batch-write-item, batch write, viele items, json datei, daten laden, testdaten, seed, UnprocessedItems, batch_writer, boto3, 25 items, float types are not supported |
| [Nur schreiben, wenn eine Bedingung stimmt](dynamodb/bedingtes-schreiben-gegen-ueberschreiben.md) | dynamodb, condition expression, bedingtes schreiben, conditional write, attribute_not_exists, überschreiben verhindern, optimistic locking, version, ConditionalCheckFailedException, the conditional request failed |
| [Tabelle nach S3 exportieren](dynamodb/export-nach-s3.md) | dynamodb, export to s3, export-table-to-point-in-time, daten exportieren, sicherung nach s3, json.gz, athena, incremental export, PointInTimeRecoveryUnavailableException, pitr |
| [Tabelle in eine zweite Region replizieren (Global Table)](dynamodb/global-table-zweite-region.md) | dynamodb, global table, globale tabelle, replica, zweite region, multi-region, replikation, disaster recovery, replica-updates, AWSServiceRoleForDynamoDBReplication, last writer wins |
| [CSV aus S3 in eine neue Tabelle importieren](dynamodb/import-aus-s3-csv.md) | dynamodb, import from s3, csv, import-table, daten importieren, migration, neue tabelle, ItemValidationError, /aws-dynamodb/imports, header, trennzeichen |
| [Items schreiben, lesen, abfragen, ändern und löschen](dynamodb/items-schreiben-lesen-abfragen.md) | dynamodb, item, put-item, get-item, query, scan, update-item, delete-item, batch-write-item, key-condition-expression, begins_with, gsi abfragen, expression-attribute-names, reserved word, condition-expression |
| [Zwischen On-demand und Provisioned umstellen](dynamodb/on-demand-und-provisioned-umstellen.md) | dynamodb, kapazität, capacity mode, on-demand, provisioned, billing mode, PAY_PER_REQUEST, rcu, wcu, auto scaling, throttling, ProvisionedThroughputExceededException, application-autoscaling |
| [Point-in-time Recovery einschalten und Tabelle wiederherstellen](dynamodb/point-in-time-recovery.md) | dynamodb, pitr, point-in-time recovery, continuous backups, backup, restore, wiederherstellen, update-continuous-backups, restore-table-to-point-in-time, recovery period, latest restorable time, neue tabelle |
| [DynamoDB Streams aktivieren und an Lambda hängen](dynamodb/streams-aktivieren.md) | dynamodb, streams, stream, change data capture, new and old images, stream view type, latest stream arn, shard, get-records, lambda trigger, event source mapping, starting position |
| [Tabelle mit Partition Key, Sort Key und GSI anlegen](dynamodb/tabelle-mit-partition-sort-key-und-gsi.md) | dynamodb, tabelle, create-table, partition key, sort key, hash, range, gsi, global secondary index, projection, on-demand, pay_per_request, attribute definitions, key schema |
| [Zwei Items in einer Transaktion ändern](dynamodb/transaktion-ueber-zwei-items.md) | dynamodb, transaktion, transaction, transact-write-items, TransactWriteItems, alles oder nichts, acid, atomar, TransactionCanceledException, ConditionalCheckFailed, client request token, lagerbestand |
| [TTL aktivieren, damit Items von selbst ablaufen](dynamodb/ttl-aktivieren.md) | dynamodb, ttl, time to live, ablauf, ablaufzeit, expiration, epoch, unix zeit, sekunden, update-time-to-live, describe-time-to-live, automatisch löschen, session |
| [Zähler hochzählen ohne vorher zu lesen](dynamodb/zaehler-mit-update-expression.md) | dynamodb, zähler, counter, atomic counter, update expression, add, set, if_not_exists, hochzählen, inkrementieren, besucherzähler, update-item, return-values, UPDATED_NEW |
| [Tabelle nur über einen Gateway Endpoint erreichbar machen](dynamodb/zugriff-nur-ueber-gateway-endpoint.md) | dynamodb, gateway endpoint, vpc endpoint, privat, ohne nat, ohne internet, aws:SourceVpce, resource-based policy, ressourcenrichtlinie, route table, prefix list, put-resource-policy, explicit deny |

## [Step Functions](step-functions/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Ablauf mit Entscheidung bauen (Step Functions)](step-functions/aufgaben/ablauf-mit-entscheidung.md) | step functions, state machine, zustandsautomat, workflow, choice, task, lambda invoke, pass, succeed, fail, asl, jsonpath, bestellung prüfen |
| Aufgabe: [Fehler abfangen und Schritt wiederholen (Retry, Catch)](step-functions/aufgaben/fehler-abfangen-und-wiederholen.md) | retry, catch, wiederholen, fehlerbehandlung, states.all, backoffrate, maxattempts, intervalseconds, sns publish, benachrichtigung bei fehler |
| [Step Functions einfach erklärt](step-functions/einfach-erklaert.md) | step functions, einfach erklärt, überblick, state machine, ablauf, workflow, mehrere schritte, orchestrierung, standard oder express, serverless, unbekannte aufgabe |
| [Auf eine Bestätigung warten mit Task Token](step-functions/auf-bestaetigung-warten-mit-task-token.md) | step functions, task token, waitForTaskToken, callback, freigabe, bestätigung, approval, send-task-success, send-task-failure, SendTaskSuccess, States.Timeout, mensch entscheidet |
| [Verzweigen mit Choice](step-functions/choice-verzweigung.md) | step functions, choice, verzweigung, bedingung, condition, if else, entscheidung, default, exists, und, oder, jsonata, States.NoChoiceMatched, fail |
| [Daten zwischen Schritten: JSONata und Variablen](step-functions/daten-zwischen-schritten-mit-jsonata-und-variablen.md) | step functions, jsonata, variablen, assign, output, arguments, $states.input, $states.result, $states.context, daten weitergeben, umformen, jsonpath, querylanguage, States.QueryEvaluationError |
| [DynamoDB direkt schreiben und lesen, ohne Lambda](step-functions/dynamodb-direkt-schreiben.md) | step functions, dynamodb putitem, getitem, updateitem, arn:aws:states:::dynamodb:putItem, ohne lambda, ConditionalCheckFailedException, dynamodb:PutItem, attribute_not_exists, eintrag speichern |
| [ECS-Task auf Fargate starten und auf das Ende warten](step-functions/ecs-task-starten-und-warten.md) | step functions, ecs runtask, runTask.sync, fargate, container job, batch, iam:PassRole, StepFunctionsGetEventsForECSTaskRule, events:PutRule, ecs:RunTask, auf task warten |
| [Erste State Machine anlegen und starten](step-functions/erste-state-machine-anlegen.md) | step functions, state machine, zustandsautomat, workflow, asl, amazon states language, pass, succeed, start-execution, create-state-machine, workflow studio, standard, querylanguage, jsonata, erste schritte |
| [Express-Workflow mit CloudWatch Logs](step-functions/express-workflow-mit-logs.md) | step functions, express, standard oder express, logging, cloudwatch logs, start-sync-execution, vendedlogs, logging-configuration, log level all error fatal, logs:CreateLogDelivery, not authorized to access the Log Destination |
| [Fehlersuche: Ausführung fehlgeschlagen](step-functions/fehlersuche-ausfuehrung-fehlgeschlagen.md) | step functions, fehlersuche, failed, execution failed, States.TaskFailed, States.Runtime, States.Timeout, States.Permissions, AccessDeniedException, get-execution-history, redrive, ausführung fehlgeschlagen, hängt, running |
| [Lambda aus Step Functions aufrufen](step-functions/lambda-aufrufen.md) | step functions, lambda invoke, task, payload, arn:aws:states:::lambda:invoke, retry, lambda:InvokeFunction, States.TaskFailed, AccessDeniedException, funktion aufrufen |
| [Jeden Eintrag einer Liste verarbeiten mit Map](step-functions/map-ueber-liste.md) | step functions, map, inline map, liste, array, schleife, for each, items, itemprocessor, itemselector, maxconcurrency, iteration |
| [Schritte gleichzeitig ausführen mit Parallel](step-functions/parallel-ausfuehren.md) | step functions, parallel, branches, gleichzeitig, zweige, zusammenführen, merge, catch, States.ALL, asl |
| [SNS und SQS direkt aufrufen, ohne Lambda](step-functions/sns-und-sqs-direkt-aufrufen.md) | step functions, sns publish, sqs sendmessage, arn:aws:states:::sns:publish, arn:aws:states:::sqs:sendMessage, ohne lambda, direkte integration, sns:Publish, sqs:SendMessage, mail senden |
| [State Machine per Ereignis und per Zeitplan starten](step-functions/start-per-eventbridge-und-zeitplan.md) | step functions, eventbridge, regel, rule, scheduler, zeitplan, cron, automatisch starten, states:StartExecution, trigger, events.amazonaws.com, scheduler.amazonaws.com |
| [State Machine über API Gateway starten, ohne Lambda](step-functions/start-ueber-api-gateway.md) | step functions, api gateway, http api, rest api, startexecution, StepFunctions-StartExecution, StartSyncExecution, first-class integration, post, curl, states:StartExecution, apigateway.amazonaws.com |
| [Warten: Sekunden oder bis zu einem Zeitpunkt](step-functions/wait-und-zeitpunkt.md) | step functions, wait, warten, pause, seconds, timestamp, zeitpunkt, verzögerung, delay, utc, iso 8601 |

## [EventBridge und Scheduler](eventbridge/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Mail bekommen, wenn eine EC2-Instanz stoppt](eventbridge/aufgaben/mail-wenn-instanz-stoppt.md) | event pattern, ereignismuster, ec2 instance state-change notification, stopped, terminated, sns, regel, rule, benachrichtigung |
| Aufgabe: [Funktion zu einer festen Zeit starten (EventBridge Scheduler)](eventbridge/aufgaben/zeitplan-mit-scheduler.md) | eventbridge scheduler, zeitplan, schedule, einmalig, at, cron, rate, zeitzone, europe/zurich, scheduler.amazonaws.com, flexible time window |
| [EventBridge einfach erklärt](eventbridge/einfach-erklaert.md) | eventbridge, einfach erklärt, überblick, ereignis, event, regel, zeitplan, scheduler, automatisch reagieren, serverless, unbekannte aufgabe |
| [Webhook aufrufen mit einer API Destination](eventbridge/api-destination-webhook.md) | eventbridge, api destination, webhook, http endpunkt, connection, api key, x-api-key, events:InvokeApiDestination, externer dienst, post, slack, https aufrufen |
| [Events archivieren und nochmals abspielen](eventbridge/archiv-und-replay.md) | eventbridge, archive, archiv, replay, nochmals abspielen, wiederholen, start-replay, create-archive, replay-name, retention, events verloren |
| [EC2 abends stoppen und morgens starten, ohne Lambda](eventbridge/ec2-abends-stoppen-morgens-starten.md) | eventbridge scheduler, ec2 stoppen, ec2 starten, stopinstances, startinstances, kosten sparen, feierabend, cron, universal target, aws-sdk:ec2:stopInstances, automatisch ausschalten |
| [Eigenen Event Bus anlegen und Events senden](eventbridge/eigener-event-bus-und-events-senden.md) | eventbridge, event bus, custom event bus, eigener bus, put-events, event senden, source, detail-type, detail, regel auf bus, event-bus-name, FailedEntryCount, custom event |
| [Event Pattern: alle Filter zum Abschreiben](eventbridge/event-pattern-filter-varianten.md) | eventbridge, event pattern, filter, prefix, suffix, anything-but, numeric, exists, wildcard, equals-ignore-case, cidr, or, oder, und, test-event-pattern, InvalidEventPatternException |
| [Events in ein anderes Konto oder eine andere Region schicken](eventbridge/events-in-anderes-konto-oder-region.md) | eventbridge, cross account, cross region, anderes konto, andere region, event bus policy, put-permission, events:PutEvents, zentraler bus, AccessDeniedException |
| [Fehlersuche: Regel löst nicht aus](eventbridge/fehlersuche-regel-loest-nicht-aus.md) | eventbridge, fehlersuche, regel löst nicht aus, rule not triggered, failedinvocations, matchedevents, triggeredrules, target wird nicht aufgerufen, event kommt nicht an, disabled, test-event-pattern |
| [Lesbare Nachricht statt JSON mit dem Input Transformer](eventbridge/input-transformer-lesbare-nachricht.md) | eventbridge, input transformer, inputpathsmap, inputtemplate, lesbare mail, nachricht umformen, text statt json, put-targets, sns |
| [Pipe: von SQS zu Step Functions](eventbridge/pipes-von-sqs-zu-step-functions.md) | eventbridge pipes, pipe, sqs, step functions, fire_and_forget, create-pipe, pipes.amazonaws.com, queue startet workflow, ohne lambda, filter |
| [Regel mit Dead-Letter-Queue und Retry](eventbridge/regel-mit-dlq-und-retry.md) | eventbridge, dlq, dead letter queue, retry, wiederholen, maximumretryattempts, maximumeventageinseconds, NO_PERMISSIONS, verlorene events, failedinvocations, zustellung fehlgeschlagen |
| [EventBridge-Regel mit Event Pattern (Beispiel: S3-Upload an SQS)](eventbridge/regel-mit-event-pattern.md) | eventbridge, regel, rule, event pattern, ereignismuster, s3 object created, aws.s3, detail-type, put-rule, put-targets, test-event-pattern, queue policy, eventbridge auf bucket aktivieren |
| [EventBridge: Zeitplan anlegen (Regel oder Scheduler)](eventbridge/regel-mit-zeitplan.md) | eventbridge, zeitplan, schedule, cron, rate, scheduled rule, eventbridge scheduler, put-rule, put-targets, create-schedule, täglich, alle 5 minuten, utc, zeitzone |
| [Regel schreibt Events in CloudWatch Logs](eventbridge/regel-schreibt-in-cloudwatch-logs.md) | eventbridge, cloudwatch logs, log group, events mitschreiben, debug, put-resource-policy, resource policy, /aws/events, ec2 state change, events ansehen |
| [S3: Mail bei Hochladen und Löschen über EventBridge](eventbridge/s3-events-ueber-eventbridge.md) | eventbridge, s3, object created, object deleted, upload, löschen, hochladen, event notification, eventbridgeconfiguration, mail, sns, prefix, suffix, dateigrösse |
| [Einmal zu einer bestimmten Zeit ausführen, mit Zeitzone](eventbridge/scheduler-einmal-mit-zeitzone.md) | eventbridge scheduler, einmalig, one-time schedule, at, zeitzone, europe/zurich, action-after-completion, delete, erinnerung, sommerzeit, scheduler.amazonaws.com |

## [SQS](sqs/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Nachrichten in fester Reihenfolge und ohne Doppelte (FIFO)](sqs/aufgaben/reihenfolge-ohne-doppelte.md) | fifo queue, .fifo, reihenfolge, message group id, deduplication id, content based deduplication, genau einmal, doppelte nachricht |
| [SQS einfach erklärt](sqs/einfach-erklaert.md) | sqs, queue, warteschlange, einfach erklärt, überblick, entkoppeln, decouple, puffer, standard oder fifo, sqs oder sns, unbekannte aufgabe |
| [Alarm, wenn die Queue zu voll wird](sqs/alarm-auf-queue-laenge.md) | sqs, cloudwatch alarm, queue länge, backlog, ApproximateNumberOfMessagesVisible, ApproximateAgeOfOldestMessage, dlq alarm, QueueName, INSUFFICIENT_DATA |
| [Nachrichten verzögert zustellen: Delay Queue und Message Timer](sqs/delay-queue-und-message-timer.md) | sqs, delay queue, message timer, DelaySeconds, delivery delay, verzögert, später zustellen, 15 minuten, ApproximateNumberOfMessagesDelayed |
| [Nachrichten aus der Dead-Letter Queue zurückschieben (Redrive)](sqs/dlq-redrive-zurueckschieben.md) | sqs, dlq, redrive, start dlq redrive, start-message-move-task, list-message-move-tasks, zurückschieben, dead-letter queue leeren, StartMessageMoveTask |
| [Fehlersuche: Nachrichten verschwinden oder kommen doppelt](sqs/fehlersuche-nachrichten-verschwinden-oder-doppelt.md) | sqs, fehlersuche, nachricht weg, nachricht verschwindet, doppelt, leere antwort, in flight, retention, duplikat, receive count, queue leer, AccessDenied |
| [FIFO-Queue anlegen: Reihenfolge und keine Duplikate](sqs/fifo-queue-anlegen.md) | sqs, fifo, .fifo, reihenfolge, duplikate, message group id, deduplication id, content-based deduplication, exactly-once, MissingParameter |
| [Long Polling einschalten](sqs/long-polling-einschalten.md) | sqs, long polling, short polling, ReceiveMessageWaitTimeSeconds, WaitTimeSeconds, receive message wait time, leere antworten, NumberOfEmptyReceives, kosten senken |
| [Message Attributes mitsenden und lesen](sqs/message-attributes-verwenden.md) | sqs, message attributes, metadaten, DataType, StringValue, message-attribute-names, messageAttributes, stringValue, attribut fehlt |
| [Bis zu 10 Nachrichten auf einmal senden und löschen](sqs/nachrichten-im-batch.md) | sqs, batch, send-message-batch, delete-message-batch, SendMessageBatch, 10 nachrichten, durchsatz, weniger aufrufe, BatchRequestTooLong, TooManyEntriesInBatchRequest |
| [SQS: Nachricht senden, empfangen, löschen und Visibility Timeout](sqs/nachrichten-senden-empfangen-loeschen.md) | sqs, send-message, receive-message, delete-message, receipt handle, visibility timeout, long polling, wait time, purge, nachricht löschen, queue leeren, change-message-visibility |
| [Python-Worker auf EC2, der eine Queue abarbeitet](sqs/python-worker-auf-ec2.md) | sqs, ec2, worker, python, boto3, systemd, user data, consumer, instance profile, long polling, Unable to locate credentials |
| [Standard-Queue mit Dead-Letter Queue (maxReceiveCount)](sqs/queue-mit-dead-letter-queue.md) | sqs, queue, standard queue, dead-letter queue, dlq, redrive policy, maxReceiveCount, deadLetterTargetArn, redrive, kaputte nachricht, retention |
| [Queue Policy: SNS und S3 dürfen senden](sqs/queue-policy-fuer-sns-und-s3.md) | sqs, queue policy, access policy, sqs:SendMessage, aws:SourceArn, aws:SourceAccount, s3 event notification, sns subscription, Unable to validate the following destination configurations |
| [Queue verschlüsseln: SSE-SQS und SSE-KMS](sqs/verschluesselung-sse-sqs-und-kms.md) | sqs, verschlüsselung, encryption, sse-sqs, sse-kms, kms key, KmsMasterKeyId, SqsManagedSseEnabled, KMS.AccessDeniedException, kms:GenerateDataKey, kms:Decrypt, alias/aws/sqs |
| [Visibility Timeout richtig setzen](sqs/visibility-timeout-richtig-setzen.md) | sqs, visibility timeout, doppelt verarbeitet, change-message-visibility, in flight, VisibilityTimeout, lambda timeout sechsfach, nachricht verlängern, freigeben |
| [Queue aus einem anderen Konto benutzen](sqs/zugriff-aus-anderem-konto.md) | sqs, cross-account, anderes konto, queue policy, principal, AccessDenied, sqs:SendMessage, get-queue-url, queue-owner-aws-account-id |

## [SNS](sns/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Jeder Empfänger bekommt nur seine Nachrichten](sns/aufgaben/nur-bestimmte-nachrichten-zustellen.md) | filter policy, filterrichtlinie, message attributes, messagebody, abonnement, sqs, fanout, bestellung, retoure |
| [SNS einfach erklärt](sns/einfach-erklaert.md) | sns, topic, verteiler, einfach erklärt, überblick, benachrichtigung, publish subscribe, pub/sub, fan-out, mail, sms, sns oder sqs, unbekannte aufgabe |
| [Queue in anderem Konto an ein Topic hängen](sns/abo-in-anderem-konto.md) | sns, sqs, cross-account, anderes konto, sns:Subscribe, topic policy, PendingConfirmation, AuthorizationError, abo fremdes konto |
| [Dead-Letter Queue für ein SNS-Abo](sns/dlq-fuer-ein-abo.md) | sns, dlq, dead-letter queue, abo, redrive policy, RedrivePolicy, deadLetterTargetArn, zustellung fehlgeschlagen, NumberOfNotificationsFailed |
| [SNS Fan-out: ein Topic an zwei SQS-Queues](sns/fanout-an-zwei-queues.md) | sns, sqs, fan-out, fanout, topic an queue, subscription sqs, queue policy, sqs:SendMessage, aws:SourceArn, raw message delivery, zwei queues, publish |
| [Fehlersuche: Mail oder Nachricht von SNS kommt nicht an](sns/fehlersuche-mail-oder-nachricht-kommt-nicht.md) | sns, fehlersuche, mail kommt nicht, PendingConfirmation, alarm ohne mail, NumberOfNotificationsFailed, NumberOfNotificationsFilteredOut, queue leer, lambda startet nicht, kms, AuthorizationError |
| [FIFO-Topic mit FIFO-Queue](sns/fifo-topic-mit-fifo-queue.md) | sns, sqs, fifo topic, .fifo, reihenfolge, message group id, deduplication, FifoTopic, ContentBasedDeduplication, InvalidParameter |
| [Filter Policy: Abo bekommt nur passende Nachrichten](sns/filter-policy-auf-nachrichteninhalt.md) | sns, filter policy, FilterPolicy, FilterPolicyScope, MessageBody, MessageAttributes, nachricht filtern, numeric, NumberOfNotificationsFilteredOut |
| [HTTPS-Endpunkt an ein SNS-Topic hängen](sns/https-endpunkt-abonnieren.md) | sns, https, webhook, endpoint, SubscriptionConfirmation, SubscribeURL, PendingConfirmation, confirm-subscription, function url, x-amz-sns-message-type |
| [Lambda startet bei jeder SNS-Nachricht](sns/lambda-als-abonnent.md) | sns, lambda, trigger, abo, subscription, protocol lambda, add-permission, lambda:InvokeFunction, sns.amazonaws.com, resource policy |
| [Pro Protokoll einen anderen Text senden](sns/nachricht-pro-protokoll-anders.md) | sns, message-structure json, message structure, default, sms kurz, email lang, sqs json, verschiedene texte, InvalidParameter, No default entry in JSON message body |
| [Raw Message Delivery: nur der reine Text kommt an](sns/raw-message-delivery.md) | sns, raw message delivery, RawMessageDelivery, json hülle, envelope, Message feld, sqs body, KeyError, message attributes |
| [SMS senden und SMS-Sandbox](sns/sms-senden-und-sandbox.md) | sns, sms, sandbox, telefonnummer, otp, verify phone number, E.164, transactional, promotional, spend limit, create-sms-sandbox-phone-number |
| [SNS-Topic mit E-Mail-Abo anlegen](sns/topic-mit-email-abo.md) | sns, topic, subscription, abo, e-mail, email, benachrichtigung, publish, pending confirmation, bestätigen, alarm benachrichtigung, notification |
| [Topic Policy: CloudWatch, EventBridge und S3 dürfen veröffentlichen](sns/topic-policy-fuer-aws-dienste.md) | sns, topic policy, access policy, sns:Publish, cloudwatch.amazonaws.com, events.amazonaws.com, s3.amazonaws.com, aws:SourceAccount, set-topic-attributes, AuthorizationError |
| [SNS-Topic mit KMS verschlüsseln](sns/verschluesselung-mit-kms.md) | sns, kms, verschlüsselung, encryption, sse, KmsMasterKeyId, alias/aws/sns, KMSAccessDeniedException, kms:GenerateDataKey, alarm kommt nicht an |
| [SNS-Zustellungen in CloudWatch Logs protokollieren](sns/zustellung-protokollieren.md) | sns, delivery status logging, zustellung protokollieren, SQSSuccessFeedbackRoleArn, SQSFailureFeedbackRoleArn, SuccessFeedbackSampleRate, log group sns, providerResponse |

## [IAM](iam/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [«AccessDenied» beheben, ohne zu viel zu erlauben](iam/aufgaben/accessdenied-beheben.md) | accessdenied, not authorized to perform, fehlersuche, explicit deny, implicit deny, bucket arn, objekt arn, least privilege, simulator, passrole |
| [IAM einfach erklärt](iam/einfach-erklaert.md) | iam, einfach erklärt, überblick, benutzer, gruppe, rolle, policy, welche rechte, unbekannte aufgabe |
| [Policy mit dem Access Analyzer prüfen](iam/access-analyzer-policy-pruefen.md) | access analyzer, validate-policy, policy prüfen, findings, SECURITY_WARNING, ERROR, INVALID_ACTION, PASS_ROLE_WITH_STAR_IN_RESOURCE, tippfehler in policy, zu viele rechte |
| [IAM-Benutzer und Gruppe anlegen, Rechte über die Gruppe geben](iam/benutzer-und-gruppe-anlegen.md) | iam user, benutzer, gruppe, user group, add-user-to-group, attach-group-policy, konsolenzugang, login profile, passwort, readonlyaccess, least privilege |
| [Credential Report und letzte Nutzung](iam/credential-report-und-letzte-nutzung.md) | credential report, audit, letzte nutzung, last accessed, unbenutzte benutzer, mfa fehlt, alter schlüssel, password_last_used, access_key_1_last_used_date, get-service-last-accessed-details, zu viele rechte |
| [Eigene IAM-Policy anlegen, anhängen und ändern](iam/eigene-policy-anlegen-und-anhaengen.md) | customer managed policy, eigene policy, create-policy, attach-role-policy, attach-group-policy, policy version, json editor, least privilege, resource arn, inline policy, put-role-policy |
| [MFA für einen IAM-Benutzer aktivieren und erzwingen](iam/mfa-fuer-benutzer-aktivieren.md) | mfa, multi-factor authentication, zwei-faktor, virtual mfa, authenticator app, totp, enable-mfa-device, create-virtual-mfa-device, aws:multifactorauthpresent, nur mit mfa, security credentials |
| [OIDC-Rolle für GitHub Actions](iam/oidc-rolle-fuer-github-actions.md) | oidc, github actions, openid connect, identity provider, AssumeRoleWithWebIdentity, token.actions.githubusercontent.com, ohne access key, id-token write, sub claim, immutable subject, deployment |
| [Passwort-Richtlinie für IAM-Benutzer setzen](iam/passwort-richtlinie-setzen.md) | password policy, passwort-richtlinie, kennwortrichtlinie, account settings, update-account-password-policy, mindestlänge, passwortablauf, max password age, password reuse, sonderzeichen |
| [Permissions Boundary setzen](iam/permissions-boundary-setzen.md) | permissions boundary, grenze, maximale rechte, delegieren, put-role-permissions-boundary, put-user-permissions-boundary, iam:PermissionsBoundary, implicit deny, no permissions boundary allows |
| [Rechte mit dem IAM Policy Simulator prüfen](iam/policy-mit-simulator-pruefen.md) | policy simulator, simulate-principal-policy, simulate-custom-policy, allowed, implicitdeny, explicitdeny, rechte testen, berechtigung prüfen, least privilege, context keys, mfa, region |
| [Rechte über Tags geben (ABAC)](iam/policy-mit-tags-abac.md) | abac, tags, aws:PrincipalTag, aws:ResourceTag, attribute based access control, team, nur eigene instanzen, start stop nach tag, dry-run, UnauthorizedOperation |
| [Nur eine Region erlauben](iam/policy-nur-eine-region-erlauben.md) | aws:RequestedRegion, region sperren, deny, NotAction, nur eu-central-1, us-east-1, explicit deny, globale dienste, region einschränken |
| [Rolle für ein anderes Konto (Cross-Account)](iam/rolle-fuer-anderes-konto.md) | cross account, anderes konto, trust policy, external id, sts:ExternalId, fremdes konto, partner, assume role, bucket in anderem konto |
| [Rolle für EC2 anlegen und als Instance Profile an die Instanz hängen](iam/rolle-fuer-ec2-mit-instance-profile.md) | iam role, rolle, instance profile, instanzprofil, trust policy, assume role, ec2 rolle, ssm core, amazonssmmanagedinstancecore, associate-iam-instance-profile, unable to locate credentials, service role |
| [Rolle übernehmen (Assume Role)](iam/rolle-uebernehmen-assume-role.md) | assume role, sts, switch role, rolle wechseln, trust policy, temporäre zugangsdaten, profil, source_profile, get-caller-identity, AccessDenied sts:AssumeRole, MaxSessionDuration |
| [Zugriffsschlüssel (Access Key) wechseln](iam/zugriffsschluessel-wechseln.md) | access key, zugriffsschlüssel, rotieren, rotation, wechseln, deaktivieren, LimitExceeded, last used, schlüssel geleakt, create-access-key, update-access-key, delete-access-key |

## [Secrets Manager](secrets-manager/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Lambda liest ein Passwort aus Secrets Manager](secrets-manager/aufgaben/lambda-liest-secret.md) | secret, get_secret_value, lambda, umgebungsvariable, passwort nicht im code, getsecretvalue, arn mit zufallszeichen, sechs zeichen |
| [Secrets Manager einfach erklärt](secrets-manager/einfach-erklaert.md) | secrets manager, kms, einfach erklärt, überblick, passwort speichern, verschlüsseln, welcher dienst, unbekannte aufgabe |
| [Fehlersuche: Secret lässt sich nicht lesen](secrets-manager/fehlersuche-secret-nicht-lesbar.md) | secrets manager, fehlersuche, AccessDeniedException, ResourceNotFoundException, InvalidRequestException, kms decrypt, timeout, Access to KMS is not allowed, GetSecretValue |
| [RDS-Masterpasswort von Secrets Manager verwalten und rotieren lassen](secrets-manager/rds-masterpasswort-von-secrets-manager-verwalten.md) | rds, masterpasswort, master user password, manage master credentials in aws secrets manager, manage-master-user-password, managed rotation, rotation rds, rotate-master-user-password, secret kms key, rds!db, rotationsplan, schedule expression |
| [Secret aus einem anderen Konto lesen (Resource Policy)](secrets-manager/resource-policy-anderes-konto.md) | secrets manager, cross-account, resource policy, put-resource-policy, kms key policy, anderes konto, AccessDeniedException, aws/secretsmanager |
| [Rotation für ein selbst angelegtes RDS-Secret mit Lambda einrichten](secrets-manager/rotation-mit-lambda-fuer-rds-secret.md) | rotation, secret rotieren, rotation function, lambda rotation, edit rotation, automatic rotation, single user, alternating users, rotate-secret, rotation-lambda-arn, rds secret, schedule expression, rotation fehlgeschlagen |
| [Secret in Secrets Manager anlegen und lesen](secrets-manager/secret-anlegen-und-lesen.md) | secrets manager, secret, geheimnis, create-secret, get-secret-value, secretstring, kms key, aws/secretsmanager, passwort speichern, api key, key/value, other type of secret |
| [Secret auf einer EC2-Instanz lesen](secrets-manager/secret-auf-ec2-lesen.md) | ec2, secret lesen, instance profile, GetSecretValue, python, boto3, Unable to locate credentials, AccessDeniedException, kein passwort im code |
| [Secret in CloudFormation erzeugen und verwenden](secrets-manager/secret-in-cloudformation-verwenden.md) | cloudformation, dynamic reference, resolve:secretsmanager, GenerateSecretString, SecretTargetAttachment, passwort in vorlage, rds, MasterUserPassword |
| [Secret als Umgebungsvariable in einem ECS-Task](secrets-manager/secret-in-ecs-task.md) | ecs, fargate, secrets, valueFrom, execution role, task definition, umgebungsvariable, ResourceInitializationError, unable to pull secrets, json key |
| [Secret in eine zweite Region replizieren](secrets-manager/secret-in-zweite-region-replizieren.md) | secrets manager, replikation, replica, replicate-secret-to-regions, zweite region, disaster recovery, remove-regions-from-replication, stop-replication-to-replica, promote |
| [Secret löschen und wiederherstellen](secrets-manager/secret-loeschen-und-wiederherstellen.md) | secrets manager, delete-secret, restore-secret, recovery window, scheduled for deletion, InvalidRequestException, name schon vergeben, force-delete-without-recovery, cancel deletion |
| [Ein Secret mit mehreren Werten (JSON)](secrets-manager/secret-mit-mehreren-werten-json.md) | secrets manager, json, key value, mehrere werte, SecretString, einzelner wert, jq, json.loads, get-random-password, zugangsdaten |
| [Secret ändern und zur alten Version zurück](secrets-manager/secret-wert-aendern-und-alte-version.md) | secrets manager, version, AWSCURRENT, AWSPREVIOUS, put-secret-value, update-secret-version-stage, rollback, alter wert, zurückrollen, staging label |
| [Secrets Manager über VPC Endpoint erreichen](secrets-manager/zugriff-ueber-vpc-endpoint.md) | secrets manager, vpc endpoint, interface endpoint, privatelink, private dns, kein internet, timeout, privates subnetz, com.amazonaws.eu-central-1.secretsmanager, endpoint policy |

## [KMS](kms/README.md)

| Seite | Stichwörter |
|---|---|
| [Eigenen KMS-Key mit Alias und automatischer Rotation anlegen](kms/eigenen-key-mit-alias-und-rotation.md) | kms, customer managed key, kundenverwalteter schlüssel, cmk, create-key, alias, create-alias, key rotation, schlüsselrotation, enable-key-rotation, symmetric, schedule-key-deletion |
| [Key Policy eines KMS-Keys anpassen](kms/key-policy-anpassen.md) | key policy, schlüsselrichtlinie, put-key-policy, get-key-policy, key users, key administrators, kms:decrypt, kms:viaservice, policy view, lockout, root, accessdenied kms |

## [Systems Manager (SSM)](ssm/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Private Datenbank vom eigenen PC erreichen, ohne offenen Port](ssm/aufgaben/private-datenbank-vom-eigenen-pc.md) | session manager, port forwarding, portweiterleitung, tunnel, rds, private datenbank, bastion, aws-startportforwardingsessiontoremotehost, session manager plugin |
| [Systems Manager einfach erklärt](ssm/einfach-erklaert.md) | ssm, systems manager, parameter store, einfach erklärt, überblick, server verwalten, welches werkzeug, unbekannte aufgabe |
| [Automation Runbook ausführen](ssm/automation-runbook-ausfuehren.md) | runbook, automation, AWS-RestartEC2Instance, start-automation-execution, AutomationAssumeRole, instanz neu starten, abläufe automatisieren |
| [SSM für alle Instanzen ohne eigenes Instance Profile](ssm/default-host-management-einschalten.md) | default host management configuration, dhmc, ohne instance profile, fleet manager, update-service-setting, AWSSystemsManagerDefaultEC2InstanceManagementRole, imdsv2, managed instance |
| [Eigenes Command-Dokument schreiben](ssm/eigenes-command-dokument.md) | ssm dokument, command document, schemaVersion 2.2, aws:runShellScript, create-document, send-command, parameter, interpolationType, wiederverwendbares skript |
| [Fehlersuche: Instanz erscheint nicht in Systems Manager](ssm/fehlersuche-instanz-erscheint-nicht.md) | managed node, instanz fehlt, TargetNotConnected, connection lost, ssm agent offline, AmazonSSMManagedInstanceCore, ssmmessages, vpc endpoint, ssm-cli get-diagnostics |
| [Inventar einschalten: welche Software ist wo installiert?](ssm/inventory-einschalten.md) | inventory, inventar, AWS-GatherSoftwareInventory, installierte software, version, list-inventory-entries, get-inventory, association |
| [Wartungsfenster anlegen (Maintenance Window)](ssm/maintenance-window-anlegen.md) | wartungsfenster, maintenance window, zeitplan, patchen nachts, register-task, register-target, cutoff, duration, zeitzone, service role |
| [Parameter Store in CloudFormation und ECS verwenden](ssm/parameter-in-cloudformation-und-ecs.md) | resolve:ssm, ssm-secure, dynamic reference, AWS::SSM::Parameter::Value, ecs secrets, valueFrom, umgebungsvariable, execution role, ResourceInitializationError |
| [Instanzen patchen: zuerst prüfen, dann installieren](ssm/patch-manager-scan-und-installation.md) | patch, update, scan, install, AWS-RunPatchBaseline, patch baseline, missing patches, reboot, NoReboot, describe-instance-patch-states, compliance |
| [Port einer Instanz auf den eigenen PC holen (Port Forwarding)](ssm/port-forwarding-zur-instanz.md) | port forwarding, tunnel, AWS-StartPortForwardingSession, localhost, private instanz, rdp, webserver ohne öffentliche ip, start-session, SessionManagerPlugin is not found |
| [Befehl mit Run Command auf Instanzen ausführen](ssm/run-command-ausfuehren.md) | run command, send-command, AWS-RunShellScript, befehl ausführen, mehrere instanzen, tag, get-command-invocation, ausgabe, standardoutput, ssm, ohne ssh |
| [Session-Manager-Sitzungen aufzeichnen (S3 und CloudWatch Logs)](ssm/session-logs-nach-s3-und-cloudwatch.md) | session logging, sitzung protokollieren, SSM-SessionManagerRunShell, preferences, audit, s3 logging, cloudwatch logging, wer hat was getippt |
| [Mit Session Manager auf eine Instanz statt SSH](ssm/session-manager-statt-ssh.md) | session manager, ssm, kein ssh, port 22 zu, start-session, managed node, ssm agent, AmazonSSMManagedInstanceCore, ping status online, vpc endpoint, ssmmessages, ec2messages |
| [Zustand immer wieder herstellen (State Manager)](ssm/state-manager-association.md) | association, state manager, regelmässig ausführen, zeitplan, create-association, cron, rate, tag target, soll-zustand, AWS-RunShellScript, start-associations-once |

## [SSM Parameter Store](ssm-parameter-store/README.md)

| Seite | Stichwörter |
|---|---|
| [Parameter nach Pfad lesen, Versionen und Verlauf ansehen](ssm-parameter-store/parameter-nach-pfad-lesen-und-versionen.md) | parameter hierarchie, pfad, path, get-parameters-by-path, recursive, get-parameters, get-parameter-history, version, label, label-parameter-version, getparametersbypath accessdenied |
| [Parameter als String und SecureString anlegen und lesen](ssm-parameter-store/string-und-securestring-anlegen-und-lesen.md) | parameter store, ssm parameter, put-parameter, get-parameter, securestring, string, stringlist, with-decryption, aws/ssm, kms key-id, konfiguration speichern, systems manager |

## [CloudWatch](cloudwatch/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Mail bekommen, wenn eine Lambda-Funktion Fehler hat](cloudwatch/aufgaben/alarm-wenn-lambda-fehler-hat.md) | alarm, lambda errors, fehler, sns, mail, metrik, summe, treat missing data, fehlende daten, insufficient data, überwachung |
| [CloudWatch einfach erklärt](cloudwatch/einfach-erklaert.md) | cloudwatch, einfach erklärt, überblick, welcher alarm, monitoring, unbekannte aufgabe |
| [Alarm mit Metric Math (z. B. Fehlerquote in Prozent)](cloudwatch/alarm-mit-metric-math.md) | metric math, expression, fehlerquote, error rate, prozent, put-metric-alarm, metrics, ReturnData, errors / invocations |
| [CloudWatch-Alarm mit SNS-Benachrichtigung](cloudwatch/alarm-mit-sns.md) | cloudwatch, alarm, put-metric-alarm, sns, benachrichtigung, threshold, schwellwert, statistic, sum, average, period, evaluation periods, cpu alarm, lambda errors, treat missing data, set-alarm-state |
| [Alarm startet eine hängende Instanz neu](cloudwatch/alarm-startet-instanz-neu.md) | reboot, recover, neu starten, status check, StatusCheckFailed_Instance, StatusCheckFailed_System, arn:aws:automate, alarm action, ec2 aktion, selbstheilung |
| [Alarm bei ungewöhnlichen Werten (Anomaly Detection)](cloudwatch/anomaly-detection-alarm.md) | anomaly detection, anomalie, band, ANOMALY_DETECTION_BAND, put-anomaly-detector, LessThanLowerOrGreaterThanUpperThreshold, kein fester schwellwert |
| [CloudWatch Agent auf EC2 installieren (RAM, Disk, Logdateien)](cloudwatch/cloudwatch-agent-auf-ec2.md) | cloudwatch agent, amazon-cloudwatch-agent, ec2, arbeitsspeicher, ram, memory, mem_used_percent, disk_used_percent, logdatei an cloudwatch, CWAgent, CloudWatchAgentServerPolicy, fetch-config, amazon linux 2023 |
| [Composite Alarm: nur melden, wenn zwei Alarme zutreffen](cloudwatch/composite-alarm.md) | composite alarm, zusammengesetzter alarm, alarm rule, AND, OR, NOT, put-composite-alarm, weniger fehlalarme, actions suppressor |
| [CloudWatch-Dashboard anlegen](cloudwatch/dashboard-anlegen.md) | cloudwatch, dashboard, widget, put-dashboard, dashboard body, metrik widget, text widget, alarm widget, line graph, number, übersicht, get-dashboard |
| [Eigene Metrik an CloudWatch senden (Custom Metric)](cloudwatch/eigene-metrik-senden.md) | cloudwatch, eigene metrik, custom metric, put-metric-data, namespace, dimension, unit, einheit, list-metrics, get-metric-statistics, boto3 put_metric_data, metriken |
| [Logs live mitlesen (Live Tail)](cloudwatch/live-tail-und-logs-mit-cli-verfolgen.md) | live tail, logs tail, follow, aws logs tail, start-live-tail, filter-log-events, echtzeit, mitlesen, fehler suchen, filter pattern |
| [Log Group mit Aufbewahrung und KMS-Key anlegen](cloudwatch/log-group-mit-retention-und-kms.md) | log group, retention, aufbewahrung, never expire, kms, verschlüsselung, associate-kms-key, put-retention-policy, key policy, logs.eu-central-1.amazonaws.com |
| [CloudWatch Logs Insights: Logs abfragen](cloudwatch/logs-insights-abfrage.md) | cloudwatch, logs insights, abfrage, query, fields, filter, stats, sort, limit, bin, @message, @timestamp, lambda report, fehler zählen, start-query, get-query-results |
| [Logs einmalig nach S3 exportieren](cloudwatch/logs-nach-s3-exportieren.md) | export task, create-export-task, logs archivieren, s3 export, bucket policy, GetBucketAcl failed, PutObject call on the given bucket failed, millisekunden |
| [Metric Filter: aus Log-Zeilen eine Metrik machen](cloudwatch/metric-filter-aus-logs.md) | metric filter, metrikfilter, logs, filter pattern, fehler zählen, ERROR, put-metric-filter, metric transformation, default value, alarm auf log, log group, put-log-events |
| [Logs sofort an eine Lambda-Funktion schicken (Subscription Filter)](cloudwatch/subscription-filter-an-lambda.md) | subscription filter, put-subscription-filter, log verarbeiten, awslogs, base64, gzip, logs.amazonaws.com, add-permission, Could not execute the lambda function |
| [Webseite automatisch testen (Synthetics Canary)](cloudwatch/synthetics-canary-fuer-webseite.md) | canary, synthetics, webseite überwachen, heartbeat, uptime, SuccessPercent, selenium, create-canary, start-canary, erreichbarkeit |

## [CloudTrail](cloudtrail/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Alle Änderungen im Konto dauerhaft aufzeichnen (Trail)](cloudtrail/aufgaben/trail-einrichten.md) | cloudtrail, trail, audit, protokoll, s3, multi-region, alle regionen, log file validation, protokolldateiprüfung, management events, verwaltungsereignisse |
| Aufgabe: [Herausfinden, wer etwas geändert oder gelöscht hat](cloudtrail/aufgaben/wer-hat-das-geloescht.md) | event history, ereignisverlauf, wer hat gelöscht, lookup-events, terminateinstances, deletebucket, username, source ip, 90 tage, untersuchung |
| [CloudTrail einfach erklärt](cloudtrail/einfach-erklaert.md) | cloudtrail, einfach erklärt, überblick, audit, protokoll, unbekannte aufgabe |
| [Alarm, wenn sich der Root-Benutzer anmeldet](cloudtrail/alarm-bei-root-anmeldung.md) | root login, root user, ConsoleLogin, metric filter, alarm, sicherheit, userIdentity.type, signin, sns mail, test-metric-filter |
| [Alarm, wenn jemand eine Security Group ändert](cloudtrail/alarm-bei-security-group-aenderung.md) | security group, AuthorizeSecurityGroupIngress, RevokeSecurityGroupIngress, ModifySecurityGroupRules, CreateSecurityGroup, metric filter, alarm, port geöffnet |
| [Bestehenden Bucket für einen Trail freigeben](cloudtrail/bucket-policy-fuer-trail.md) | bucket policy, InsufficientS3BucketPolicyException, aws:SourceArn, bucket-owner-full-control, prefix, s3-key-prefix, bestehender bucket, policy ergänzen |
| [Data Events für Lambda und DynamoDB](cloudtrail/data-events-fuer-lambda-und-dynamodb.md) | data events, Invoke, PutItem, GetItem, DeleteItem, put-event-selectors, advanced event selectors, AWS::Lambda::Function, AWS::DynamoDB::Table, wer hat aufgerufen |
| [Data Events für S3: wer hat welche Datei gelesen oder gelöscht?](cloudtrail/data-events-fuer-s3.md) | data events, datenereignisse, GetObject, PutObject, DeleteObject, put-event-selectors, advanced event selectors, objektzugriff, resources.ARN, wer hat datei gelöscht |
| [Auf einen API-Aufruf sofort reagieren (EventBridge)](cloudtrail/event-an-eventbridge-weiterleiten.md) | AWS API Call via CloudTrail, event pattern, eventbridge regel, detail-type, eventName, sns, input transformer, security group, FailedInvocations |
| [Event History durchsuchen: wer hat was gemacht?](cloudtrail/event-history-durchsuchen.md) | event history, ereignisverlauf, lookup-events, 90 tage, wer hat, username, eventname, resourcename, read only, zeitraum, csv, throttling |
| [Abgelehnte Zugriffe finden (AccessDenied)](cloudtrail/fehlgeschlagene-zugriffe-finden.md) | access denied, AccessDenied, UnauthorizedOperation, errorCode, errorMessage, decode-authorization-message, encoded authorization failure message, fehlende berechtigung, failed authentication |
| [CloudTrail Insights einschalten (ungewöhnliche Aktivität)](cloudtrail/insights-einschalten.md) | insights, anomalie, ApiCallRateInsight, ApiErrorRateInsight, put-insight-selectors, ungewöhnliche aktivität, InsightNotEnabledException, CloudTrail-Insight |
| [Trail-Logs aus S3 laden und mit jq lesen](cloudtrail/log-datei-aus-s3-lesen-mit-jq.md) | json.gz, zcat, jq, log datei lesen, Records, AWSLogs, s3 sync, userIdentity, sourceIPAddress, eventName, digest |
| [Prüfen, ob jemand Trail-Logs verändert hat](cloudtrail/log-dateien-auf-aenderung-pruefen.md) | log file validation, integrität, digest, validate-logs, sha-256, manipulation, hash value doesn't match, not found, enable-log-file-validation |
| [Trail-Logs mit eigenem KMS-Key verschlüsseln](cloudtrail/log-dateien-verschluesseln-mit-kms.md) | sse-kms, kms key, key policy, update-trail, kms-key-id, GenerateDataKey, InsufficientEncryptionPolicyException, logs verschlüsseln |
| [CloudTrail-Logs mit Athena abfragen (SQL)](cloudtrail/logs-mit-athena-abfragen.md) | athena, sql, create external table, partition projection, cloudtrail logs, useridentity, start-query-execution, abfrage, query result location, cloudtrail lake |
| [Trail für alle Regionen anlegen](cloudtrail/trail-fuer-alle-regionen.md) | trail, multi-region trail, create-trail, start-logging, audit, s3 bucket, is-multi-region-trail, include global service events, IsLogging, InsufficientS3BucketPolicyException |
| [Trail an CloudWatch Logs senden](cloudtrail/trail-nach-cloudwatch-logs.md) | cloudtrail, cloudwatch logs, log group, rolle, CloudTrail_CloudWatchLogs_Role, update-trail, cloud-watch-logs-log-group-arn, InvalidCloudWatchLogsRoleArnException, logs insights |

## [CloudFormation](cloudformation/README.md)

| Seite | Stichwörter |
|---|---|
| Aufgabe: [Webserver mit einer Vorlage aufbauen (CloudFormation)](cloudformation/aufgaben/webserver-als-vorlage.md) | template, vorlage, yaml, stack, ec2, security group, user data, fn::base64, sub, parameter, outputs, ami ssm parameter |
| [CloudFormation einfach erklärt](cloudformation/einfach-erklaert.md) | cloudformation, einfach erklärt, überblick, infrastructure as code, vorlage lesen, unbekannte aufgabe |
| [Eine Vorlage für Test und Produktion (Conditions und Mappings)](cloudformation/bedingungen-und-mappings.md) | conditions, mappings, Fn::If, Fn::FindInMap, Fn::Equals, AWS::NoValue, umgebung, test, prod, parameter, instanztyp |
| [Von Hand angelegte Ressource in einen Stack übernehmen](cloudformation/bestehende-ressource-importieren.md) | resource import, importieren, change set type import, resources-to-import, bestehende ressource, IMPORT_COMPLETE, already exists, DeletionPolicy |
| [Stack wartet, bis der Webserver wirklich läuft (cfn-init, CreationPolicy)](cloudformation/cfn-init-und-creation-policy.md) | cfn-init, cfn-signal, CreationPolicy, ResourceSignal, user data, AWS::CloudFormation::Init, Failed to receive 1 resource signal(s), timeout, webserver |
| [Daten behalten, wenn der Stack gelöscht wird (DeletionPolicy)](cloudformation/deletion-policy-daten-behalten.md) | DeletionPolicy, UpdateReplacePolicy, Retain, Snapshot, RetainExceptOnCreate, termination protection, löschschutz, daten behalten, rds, s3, dynamodb |
| [Drift eines Stacks erkennen](cloudformation/drift-erkennen.md) | drift, drift detection, detect-stack-drift, drifted, in_sync, modified, deleted, view drift results, describe-stack-resource-drifts, von hand geändert, abweichung, stack actions |
| [Werte zwischen Stacks weitergeben (Export und ImportValue)](cloudformation/exports-und-imports-zwischen-stacks.md) | export, Fn::ImportValue, outputs, cross stack reference, list-exports, list-imports, cannot be deleted as it is in use, netzwerk stack |
| [Fehlersuche: Stack macht Rollback](cloudformation/fehlersuche-rollback.md) | ROLLBACK_COMPLETE, ROLLBACK_IN_PROGRESS, UPDATE_ROLLBACK_FAILED, CREATE_FAILED, DELETE_FAILED, Resource creation cancelled, continue-update-rollback, disable-rollback, stack failure options, InsufficientCapabilities |
| [Lambda-Funktion mit eigener Rolle als Vorlage](cloudformation/lambda-mit-rolle-als-vorlage.md) | lambda vorlage, AWS::Lambda::Function, AWS::IAM::Role, ZipFile, inline code, CAPABILITY_IAM, InsufficientCapabilitiesException, umgebungsvariable, log group |
| [Nested Stacks: grosse Vorlage aufteilen](cloudformation/nested-stacks.md) | nested stack, AWS::CloudFormation::Stack, TemplateURL, package, root stack, CAPABILITY_AUTO_EXPAND, verschachtelt, modul |
| [S3-Bucket mit Bucket Policy als Vorlage](cloudformation/s3-bucket-mit-policy-als-vorlage.md) | bucket vorlage, AWS::S3::Bucket, AWS::S3::BucketPolicy, https erzwingen, versioning, lifecycle, verschlüsselung, public access block, template |
| [Stack aus einer Vorlage erstellen (Beispiel: privater S3-Bucket)](cloudformation/stack-aus-vorlage-erstellen.md) | cloudformation, cfn, stack, create-stack, template, vorlage, yaml, s3 bucket, upload a template file, deploy, rollback, create_failed, stack events, outputs |
| [Stack löschen, auch wenn es hängt (DELETE_FAILED)](cloudformation/stack-loeschen.md) | delete-stack, stack löschen, delete_failed, retain resources, force delete, deletionpolicy, retain, termination protection, bucket nicht leer, aufräumen, teardown, delete_complete |
| [Stack mit einem Change Set aktualisieren](cloudformation/stack-mit-change-set-aktualisieren.md) | change set, änderungssatz, create-change-set, execute-change-set, describe-change-set, stack update, aktualisieren, replacement, use-previous-template, usepreviousvalue, vorschau, update_complete |
| [Vorlage mit Parameters, Conditions und Outputs schreiben](cloudformation/vorlage-mit-parametern-und-outputs.md) | cloudformation template, parameters, parameter, outputs, export, importvalue, ref, getatt, sub, conditions, if, novalue, allowedvalues, aws::ec2::vpc::id, pseudo parameter, stackname |
| [VPC mit öffentlichen und privaten Subnetzen als Vorlage](cloudformation/vpc-als-vorlage.md) | vpc vorlage, template, subnetz, internet gateway, nat gateway, route table, zwei az, Fn::GetAZs, Fn::Cidr, yaml |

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
