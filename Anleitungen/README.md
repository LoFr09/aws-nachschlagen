[Startseite](../README.md) · [Policys](../Policy/INDEX.md)

# Alle Anleitungen

Mit Ctrl+F nach einem Stichwort suchen. Klick auf den Dienst öffnet seine eigene Seite.

Mit KI-Unterstützung (Claude) erstellt. Die Anleitungen sind nicht Schritt für Schritt in AWS nachgespielt, und Menünamen in der Konsole können abweichen.

Neue eigene Anleitung: `_vorlage.md` kopieren.

## Ganze Beispiele von Anfang bis Ende

| Beispiel | Stichwörter |
|---|---|
| [Container Webseite](ablaeufe/container-webseite.md) | ecs, fargate, container, webseite, öffentliches image, httpd, task definition, aufgabendefinition, einstiegspunkt, entrypoint, befehl, command, awslogs, protokollgruppe, log group, öffentliche ip, service, ohne load balancer, Container-Webseite, Webseite im Container laufen lassen (Fargate) |
| [Eigenes Netz](ablaeufe/eigenes-netz.md) | vpc, subnetz, öffentlich, privat, internet gateway, route table, routing-tabelle, ohne nat, private instanz, sg referenz, python http.server, curl intern, isoliert, Eigenes Netz mit öffentlichem und privatem Server (VPC) |
| [Funktion S3](ablaeufe/funktion-s3.md) | lambda, python, s3, putobject, ausführungsrolle, execution role, least privilege, reports, präfix, block public access, test event, accessdenied, S3-Bucket, Funktion speichert Dateien in S3 (Lambda) |
| [Interne Namen](ablaeufe/interne-namen.md) | route 53, private hosted zone, privat gehostete zone, interner name, a record, cname, zweiter name, ttl, dig, nslookup, enablednshostnames, enablednssupport, vpc dns, nxdomain, A-Record, Eigene Namen nur im internen Netz (Route 53) |
| [Last Alarm](ablaeufe/last-alarm.md) | cloudwatch alarm, cpuutilization, autoscalinggroupname, sns, mail, email, pendingconfirmation, einfache skalierung, simple scaling, plus eine instanz, alarm testen, set-alarm-state, period 300, CPU-Alarm, Bei viel Last: Mail schicken und Server dazunehmen |
| [S3 Webseite](ablaeufe/s3-webseite.md) | s3, static website hosting, statische webseite, index.html, error.html, fehlerseite, 404, 403, bucket policy, öffentlich, block public access, acl gesperrt, website endpoint, Einfache Webseite ohne Server (S3) |
| [Webserver](ablaeufe/webserver.md) | ec2, webserver, httpd, apache, user data, benutzerdaten, instance-id, statusseite, port 80, kein ssh, port 22 zu, öffentliche ip, amazon linux 2023, Webserver starten den alle sehen (EC2) |
| [Zwei Server](ablaeufe/zwei-server.md) | alb, load balancer, auto scaling group, asg, target group, zielgruppe, launch template, startvorlage, zwei az, health check, /health, elb health check, unhealthy, 502, 504, min max desired, Zonen, Zwei Server mit Load Balancer kaputte werden ersetzt |

## [EC2](ec2/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [SSH kaputt](ec2/aufgaben/ssh-kaputt.md) | fehlersuche, troubleshooting, ssh, port 22, connection timed out, permission denied, connection refused, instanz gestoppt, security group, meine ip, öffentliche ip, route table, network acl, Defekte, SSH geht nicht mehr |
| [EC2 einfach erklärt](ec2/einfach-erklaert.md) | ec2, ebs, einfach erklärt, überblick, server, instanz, festplatte, welcher weg, unbekannte aufgabe |
| [Feste IP](ec2/feste-ip.md) | elastic ip, eip, feste ip, statische ip, allocate-address, associate-address, release-address, öffentliche ip bleibt, kosten, Instanz, Feste IP-Adresse für einen Server (Elastic IP) |
| [Firewall](ec2/firewall.md) | security group, sg, port 80, port 443, kein ssh, port 22, inbound, eingehend, firewall, source group, alb, webserver, Firewall für einen Webserver (Security Group) |
| [Hilfe: Startskript](ec2/hilfe-startskript.md) | user data, benutzerdaten, startskript, cloud-init, cloud-init-output.log, cloud-init status, skript läuft nicht, get-console-output, system log, dnf fehlgeschlagen, base64, Fehler, Hilfe: Startskript läuft nicht (User Data) |
| [Instanztyp ändern](ec2/instanztyp-aendern.md) | instanztyp ändern, resize, change instance type, vertikal skalieren, t3.micro, t3.small, stop start, modify-instance-attribute, architektur, x86_64, arm64, EC2-Instanz, Server grösser oder kleiner machen (Instanztyp) |
| [Launch Template](ec2/launch-template.md) | launch template, startvorlage, version, default version, $latest, user data base64, auto scaling, security group im template, imdsv2, create-launch-template, Webserver, Vorlage für neue Server (Launch Template) |
| [Löschschutz](ec2/loeschschutz.md) | termination protection, stop protection, löschschutz, stoppschutz, disableApiTermination, disableApiStop, instanz lässt sich nicht löschen, Server vor Löschen und Stoppen schützen |
| [Metadaten (IMDSv2)](ec2/metadaten-imdsv2.md) | imdsv2, imds, instance metadata, metadaten, token, put, 169.254.169.254, instance-id, http-tokens required, 401 unauthorized, curl, hop limit, Server fragt seine eigenen Daten ab (IMDSv2) |
| [Privater Webserver](ec2/privater-webserver.md) | privates subnetz, private subnet, kein internet, ohne nat, ohne öffentliche ip, user data, python, http.server, httpd fehlt, dnf scheitert, curl error 28, timeout, unable to find a match, systemd, get-console-output, systemlog, nur aus der vpc erreichbar, Webserver ohne Internet im privaten Netz |
| [Server kopieren](ec2/server-kopieren.md) | ami, image, golden image, create-image, eigenes abbild, no-reboot, deregister, snapshot, owners self, vorlage, launch template ami, Instanz, Server kopieren (eigenes AMI) |
| [SSH Schlüssel](ec2/ssh-schluessel.md) | key pair, schlüsselpaar, ssh key, pem, ppk, rsa, ed25519, create-key-pair, import-key-pair, private key, chmod 400, SSH-Schlüssel erstellen (Key Pair) |
| [Status Checks](ec2/status-checks.md) | status check, system status, instance status, StatusCheckFailed_System, auto recovery, recover, ec2:recover, impaired, cloudwatch alarm, selbstheilung, einzelne instanz, Ist der Server gesund? (Status Checks) |
| [Webserver starten](ec2/webserver-starten.md) | ec2, run-instances, user data, benutzerdaten, webserver, apache, httpd, dnf, amazon linux 2023, instance-id, imdsv2, kein key pair, öffentliche ip, startseite, Webserver mit Startskript (User Data) |
| [Windows Server](ec2/windows-server.md) | windows server, rdp, remote desktop, port 3389, administrator passwort, get-password-data, key pair rsa, mstsc, remmina, decrypt password, Windows-Instanz, Windows-Server starten und verbinden (RDP) |

## [EBS](ebs/README.md)

| Seite | Stichwörter |
|---|---|
| [Disk vergrössern](ebs/disk-vergroessern.md) | ebs, volume vergrössern, resize, modify-volume, elastic volumes, growpart, xfs_growfs, resize2fs, partition, optimizing, speicher voll, root volume, EBS-Volume, Dateisystem, Festplatte vergrössern (EBS) |
| [Snapshot](ebs/snapshot.md) | ebs, snapshot, backup, sicherung, create-snapshot, wiederherstellen, restore, volume aus snapshot, andere az, delete-snapshot, EBS-Snapshot, Festplatte sichern und wiederherstellen (Snapshot) |
| [Zweite Disk](ebs/zweite-disk.md) | ebs, volume, datenträger, attach-volume, mkfs, xfs, mount, fstab, uuid, nofail, lsblk, nvme, /data, gleiche az, EBS-Volume, Zweite Festplatte an einen Server hängen (EBS) |

## [EC2 Auto Scaling](auto-scaling/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Feste Zeiten](auto-scaling/aufgaben/feste-zeiten.md) | geplante aktion, scheduled action, scheduled scaling, uhrzeit, büroöffnungszeiten, nachts herunterfahren, cron, zeitzone, kosten sparen, Instanzen, Zu festen Zeiten mehr Server |
| [Auto Scaling einfach erklärt](auto-scaling/einfach-erklaert.md) | auto scaling, asg, einfach erklärt, überblick, skalieren, welche skalierung, mehr server, unbekannte aufgabe |
| [Anfragen Skalierung](auto-scaling/anfragen-skalierung.md) | ALBRequestCountPerTarget, request count per target, anfragen pro ziel, target tracking, ResourceLabel, load balancer, scaling policy, Skalieren, Instanz, Mehr Server bei vielen Anfragen |
| [CPU Skalierung](auto-scaling/cpu-skalierung.md) | target tracking, scaling policy, skalierungsrichtlinie, cpu, ASGAverageCPUUtilization, zielwert 50, put-scaling-policy, alarmhigh, alarmlow, scale out, scale in, cloudwatch alarm, CPU-Auslastung, Mehr Server bei hoher CPU (Target Tracking) |
| [Health Check](auto-scaling/health-check.md) | health check type, elb health check, health-check-type ELB, grace period, unhealthy instanz ersetzen, webserver abgestürzt, selbstheilung, Group, Kaputte Server automatisch ersetzen (Health Check) |
| [Hilfe: Server](auto-scaling/hilfe-server.md) | instanz startet nicht, launch failed, activity history, describe-scaling-activities, StatusMessage, insufficient capacity, security group does not exist, Client.InternalError, You are not authorized to use launch template, suspended processes, Fehlersuche, Instanzen, Hilfe: Es starten keine Server |
| [Last testen](auto-scaling/last-testen.md) | lasttest, cpu last, stress, yes, scale out testen, scale in, run command, scaling activities, cpuutilization, detailed monitoring, skaliert nicht, Skalierung, CPU-Last, Testen ob bei Last Server dazukommen |
| [Lifecycle Hook](auto-scaling/lifecycle-hook.md) | lifecycle hook, EC2_INSTANCE_LAUNCHING, Pending:Wait, complete-lifecycle-action, heartbeat timeout, CONTINUE, ABANDON, user data, put-lifecycle-hook, bootstrap, Instanz, Setup, Betrieb, Server erst benutzen wenn er fertig ist (Lifecycle Hook) |
| [Mit Loadbalancer](auto-scaling/mit-loadbalancer.md) | auto scaling group, asg, launch template, alb, target group, min max desired, zwei az, health check type elb, grace period, gruppenmetriken, enable-metrics-collection, selbstheilung, Mehrere Server hinter einem Load Balancer |
| [Ohne Loadbalancer](auto-scaling/ohne-loadbalancer.md) | auto scaling group, asg, ohne load balancer, worker, selbstheilung, feste anzahl, health check ec2, create-auto-scaling-group, launch template, min max desired, Mehrere Server ohne Load Balancer |
| [Queue Skalierung](auto-scaling/queue-skalierung.md) | sqs, queue länge, backlog per instance, worker skalieren, ApproximateNumberOfMessagesVisible, GroupInServiceInstances, metric math, customized metric, target tracking, SQS-Queue, Mehr Server bei voller Queue |
| [Server erneuern](auto-scaling/server-erneuern.md) | instance refresh, rolling update, neue version, launch template version, start-instance-refresh, min healthy percentage, instance warmup, skip matching, rollback, instanzen ersetzen, Launch-Template-Version, Alle Server auf den neuen Stand bringen (Instance Refresh) |
| [Server Mail](auto-scaling/server-mail.md) | benachrichtigung, notification, sns, mail, EC2_INSTANCE_LAUNCH, EC2_INSTANCE_TERMINATE, EC2_INSTANCE_LAUNCH_ERROR, activity notifications, put-notification-configuration, Group, Instanzen, Mail wenn ein Server dazukommt oder wegfällt |
| [Server schützen](auto-scaling/server-schuetzen.md) | scale-in protection, instance protection, standby, enter-standby, exit-standby, wartung, instanz aus gruppe nehmen, set-instance-protection, ProtectedFromScaleIn, Einen Server vor dem Löschen schützen |
| [Spot Server](auto-scaling/spot-server.md) | mixed instances policy, spot instanzen, on-demand, kosten sparen, OnDemandBaseCapacity, OnDemandPercentageAboveBaseCapacity, price-capacity-optimized, capacity rebalancing, AWSServiceRoleForEC2Spot, Group, Instanztypen, Geld sparen mit Spot-Servern |
| [Step Scaling](auto-scaling/step-scaling.md) | step scaling, stufenweise skalieren, scaling policy, cloudwatch alarm, StepScaling, step adjustments, MetricIntervalLowerBound, execute-policy, scale out, scale in, CloudWatch-Alarmen, Bei viel Last gleich mehrere Server dazu (Step Scaling) |
| [Vorlage wechseln](auto-scaling/vorlage-wechseln.md) | launch template version, $Latest, $Default, neue version, version wechseln, zurück zur alten version, rollback, update-auto-scaling-group, modify-launch-template, Launch-Template-Version, Neue Server mit anderer Vorlage starten |
| [Warm Pool](auto-scaling/warm-pool.md) | warm pool, vorgewärmte instanzen, Warmed:Stopped, Warmed:Pending:Wait, put-warm-pool, langer start, bootzeit, lifecycle hook, reuse on scale in, hibernated, Hochskalieren, Server vorbereiten damit sie schnell starten (Warm Pool) |

## [Elastic Load Balancing](elb/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Zwei Anwendungen](elb/aufgaben/zwei-anwendungen.md) | pfadbasiert, path based routing, listener rule, listener-regel, /api/*, zwei target groups, priorität, fixed response, host header, Zwei Anwendungen ein Load Balancer |
| [Load Balancer einfach erklärt](elb/einfach-erklaert.md) | elb, load balancer, alb, nlb, einfach erklärt, überblick, welcher load balancer, unbekannte aufgabe |
| [Access Logs](elb/access-logs.md) | access logs, zugriffsprotokoll, s3, bucket policy, logdelivery.elasticloadbalancing.amazonaws.com, access_logs.s3.enabled, Access Denied for bucket, ELBAccessLogTestFile, ALB, Alle Anfragen aufschreiben (Access Logs) |
| [ALB erstellen](elb/alb-erstellen.md) | alb, application load balancer, target group, zielgruppe, listener, port 80, health check, internet-facing, zwei az, register-targets, dns name, lastverteilung, HTTP-Listener, Load Balancer für Webseiten erstellen (ALB) |
| [Blue Green](elb/blue-green.md) | blue green deployment, canary, weighted target groups, gewichtung, forward config, neue version ausrollen, rollback, modify-listener, AWSALBTG, Blue/Green, Neue Version zuerst für wenige (Blue Green) |
| [Domain Regel](elb/domain-regel.md) | host-header, host regel, host based routing, subdomain, mehrere domains, ein load balancer, listener rule, create-rule, wildcard, ALB, Anfragen, Hostname, Je nach Domain anderer Server (Host-Regel) |
| [Feste Antwort](elb/feste-antwort.md) | fixed-response, feste antwort, wartungsseite, 503, redirect, umleitung, 301, 302, pfad sperren, 403, listener rule, ALB, Feste Antwort oder Umleitung ohne Server |
| [Hilfe: Loadbalancer](elb/hilfe-loadbalancer.md) | 502 bad gateway, 503 service unavailable, 504 gateway timeout, alb fehler, target health, idle timeout, HTTPCode_ELB_5XX_Count, HTTPCode_Target_5XX_Count, Target.Timeout, Fehlersuche, Hilfe: Load Balancer meldet 502 503 oder 504 |
| [Hilfe: Unhealthy](elb/hilfe-unhealthy.md) | health check, unhealthy, healthy, target health, describe-target-health, matcher, 403, 502, 503, timeout, reason code, health check path, target.timeout, responsecodemismatch, Group, Ziele, Hilfe: Server ist unhealthy (Health Check) |
| [HTTPS](elb/https.md) | https, port 443, acm, zertifikat, certificate, tls, ssl, redirect, umleitung, http auf https, 301, dns validierung, cname, route 53, ssl policy, selbstsigniert, HTTPS-Listener, ACM-Zertifikat, HTTPS am Load Balancer einschalten |
| [Interner Loadbalancer](elb/interner-loadbalancer.md) | internal load balancer, interner alb, scheme internal, private subnetze, backend, app tier, mehrschichtige architektur, nicht aus dem internet erreichbar, Internen, Application, Load Balancer nur fürs interne Netz |
| [Lambda Ziel](elb/lambda-ziel.md) | lambda target group, target-type lambda, alb lambda, add-permission, elasticloadbalancing.amazonaws.com, 502 bad gateway, statusCode, isBase64Encoded, serverless, Lambda-Funktion, Ziel, Funktion hinter dem Load Balancer (Lambda) |
| [Mehrere Zertifikate](elb/mehrere-zertifikate.md) | sni, mehrere zertifikate, mehrere domains, https, acm, add-listener-certificates, zertifikatswarnung, NET::ERR_CERT_COMMON_NAME_INVALID, server name indication, HTTPS-Listener, Mehrere Zertifikate am Load Balancer (SNI) |
| [NLB erstellen](elb/nlb-erstellen.md) | network load balancer, nlb, tcp, layer 4, feste ip, elastic ip, cross-zone, client ip, create-load-balancer type network, target group tcp, Load Balancer für alles ausser Webseiten (NLB) |
| [Pfad Regel](elb/pfad-regel.md) | path-pattern, pfad regel, path based routing, listener rule, create-rule, priority, url rewrite, /api, PriorityInUse, 404, ALB, Anfragen, Je nach Pfad anderer Server (Pfad-Regel) |
| [Server wegnehmen](elb/server-wegnehmen.md) | deregistration delay, connection draining, draining, ziel entfernen dauert, deployment langsam, 300 sekunden, deregistration_delay.timeout_seconds, unused, Server sanft wegnehmen (Deregistration Delay) |
| [Sticky Sessions](elb/sticky-sessions.md) | sticky sessions, session affinity, stickiness, cookie, AWSALB, lb_cookie, app_cookie, login verloren, warenkorb weg, modify-target-group-attributes, Besucher bleibt beim gleichen Server (Sticky Sessions) |

## [Lambda](lambda/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Bucket lesen](lambda/aufgaben/bucket-lesen.md) | troubleshooting, fehlersuche, lambda, s3, listbucket, getobject, accessdenied, umgebungsvariable, bucket_name, timeout, handler, logs, statuscode 500, Defekte, Lambda-Funktion, S3-Dateien, Funktion kann den Bucket nicht lesen |
| Üben: [Kontakte holen](lambda/aufgaben/kontakte-holen.md) | lambda, python, api, json, 404, text formatieren, übung code schreiben, Kontakte von einer Adresse holen |
| Üben: [Quittung machen](lambda/aufgaben/quittung-machen.md) | lambda, python, event, liste, schleife, summe, rabatt, text formatieren, übung code schreiben, ohne api, Quittung aus einer Bestellung machen |
| [Lambda einfach erklärt](lambda/einfach-erklaert.md) | lambda, serverless, einfach erklärt, überblick, welcher trigger, welche einstellung, funktion ohne server, unbekannte aufgabe |
| [Code ändern](lambda/code-aendern.md) | lambda, code ändern, deploy, update function code, zip, neu hochladen, timeout, memory, handler ändern, function updated, konfiguration, Lambda-Code, Code ändern und speichern (Deploy) |
| [Container Image](lambda/container-image.md) | lambda, container image, docker, ecr, package-type image, ImageUri, dockerfile, public.ecr.aws/lambda/python, provenance, InvalidParameterValueException, image manifest not supported, Lambda-Funktion, Container-Image, Funktion aus einem Container starten |
| [Daten holen](lambda/daten-holen.md) | lambda, python, code schreiben, api abfragen, json, 404, urllib, text formatieren, handler, syntaxerror, unexpected indent, keyerror, Daten von einer Adresse holen (Code zum Kopieren) |
| [DynamoDB Auslöser](lambda/dynamodb-ausloeser.md) | lambda, dynamodb streams, trigger, event source mapping, AWSLambdaDynamoDBExecutionRole, NEW_AND_OLD_IMAGES, TRIM_HORIZON, LATEST, insert, modify, remove, GetRecords, batchItemFailures, Änderungen, DynamoDB-Tabelle, Funktion startet wenn sich eine Tabelle ändert |
| [Fehler Queue](lambda/fehler-queue.md) | lambda, destination, on failure, on success, dead-letter queue, dlq, asynchron, invocation-type event, retry, put-function-event-invoke-config, sqs:SendMessage, RetriesExhausted, DestinationDeliveryFailures, Fehlgeschlagene Aufrufe aufheben (DLQ) |
| [Function URL](lambda/function-url.md) | lambda, function url, url, https, öffentlich, auth type, NONE, AWS_IAM, InvokeFunctionUrl, cors, curl, 403 forbidden, ohne api gateway, Funktion im Browser aufrufen (Function URL) |
| [Funktion erstellen](lambda/funktion-erstellen.md) | lambda, funktion erstellen, create function, python, execution role, ausführungsrolle, trust policy, zip, deployment, handler, lambda_function, AWSLambdaBasicExecutionRole, Lambda-Funktion, Funktion erstellen (mit Rolle) |
| [Funktion testen](lambda/funktion-testen.md) | lambda, test event, testen, invoke, payload, logs, cloudwatch logs, log group, /aws/lambda, fehler finden, logs tail, accessdenied, Test-Event, Funktion testen und Fehler lesen |
| [Gleichzeitige Aufrufe](lambda/gleichzeitige-aufrufe.md) | lambda, concurrency, reserved concurrency, provisioned concurrency, throttling, TooManyRequestsException, Rate Exceeded, 429, cold start, kaltstart, gleichzeitige aufrufe, UnreservedConcurrentExecution, Wie viele gleichzeitig laufen (Concurrency) |
| [Hilfe: Funktion](lambda/hilfe-funktion.md) | lambda, internal server error, Runtime.HandlerNotFound, Runtime.ImportModuleError, handler missing on module, cannot find module, unable to import module, KeyError, os.environ, runtime, laufzeit, handler, Fehlersuche, Hilfe: Funktion gibt einen Fehler |
| [Laufzeit & Handler](lambda/laufzeit-handler.md) | lambda, handler, laufzeit, runtime, laufzeiteinstellungen, runtime settings, def, event context, datei.funktion, no module named, handler missing on module, einstiegspunkt |
| [Layer](lambda/layer.md) | lambda, layer, pip, requests, python paket, bibliothek, abhängigkeit, create-layer, publish-layer-version, no module named, Runtime.ImportModuleError, /opt/python, Python-Paket dazugeben (Layer) |
| [Privates Netz](lambda/privates-netz.md) | lambda, vpc, private subnetze, security group, vpc-config, AWSLambdaVPCAccessExecutionRole, eni, rds aus lambda, nat gateway, internetzugriff, vpc endpoint, timeout, Lambda-Funktion, Funktion darf ins private Netz (VPC) |
| [S3 Auslöser](lambda/s3-ausloeser.md) | lambda, s3 trigger, s3 event, upload, objectcreated, event notification, bucket notification, add-permission, resource-based policy, prefix, suffix, unquote_plus, S3-Upload, S3-Trigger, Funktion startet wenn eine Datei kommt (S3) |
| [SQS Auslöser](lambda/sqs-ausloeser.md) | lambda, sqs trigger, event source mapping, queue, batch size, visibility timeout, AWSLambdaSQSQueueExecutionRole, worker, nachrichten verarbeiten, ReportBatchItemFailures, SQS-Queue, SQS-Trigger, Funktion verarbeitet Nachrichten aus einer Queue (SQS) |
| [Timeout & Speicher](lambda/timeout-speicher.md) | lambda, timeout, memory, speicher, memory-size, task timed out, Runtime.OutOfMemory, signal killed, max memory used, report zeile, langsam, cpu, 128 mb, Laufzeit und Speicher einstellen (Timeout) |
| [Umgebungsvariablen](lambda/umgebungsvariablen.md) | lambda, umgebungsvariablen, environment variables, env, os.environ, konfiguration, tabellenname, bucketname, update function configuration, variables, Lambda-Funktion, Umgebungsvariablen eintragen (Werte neben dem Code) |
| [Version & Alias](lambda/version-alias.md) | lambda, version, alias, publish-version, create-alias, update-alias, $LATEST, qualifier, weighted alias, routing-config, canary, rollback, traffic aufteilen, Version festhalten und umschalten (Alias) |
| [Zeitplan](lambda/zeitplan.md) | lambda, zeitplan, schedule, cron, rate, eventbridge trigger, cloudwatch events, regelmässig, täglich, alle 5 minuten, add trigger, Funktion nach Zeitplan starten |

## [ECS (Fargate)](ecs/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Passwort geben](ecs/aufgaben/passwort-geben.md) | secrets, valuefrom, secrets manager, parameter store, umgebungsvariable, execution role, getsecretvalue, resourceinitializationerror, kein klartext, Passwort sicher in den Container geben |
| Üben: [Zwei Container](ecs/aufgaben/zwei-container.md) | fargate, service, zwei tasks, desired count 2, alb, target group ip, zwei az, hochverfügbar, whoami, health check 404, Container-Service, Zwei Container hinter einem Load Balancer |
| [ECS einfach erklärt](ecs/einfach-erklaert.md) | ecs, fargate, container, einfach erklärt, überblick, cluster, service, task, task definition, unbekannte aufgabe |
| [Container öffnen](ecs/container-oeffnen.md) | ecs exec, execute-command, enable-execute-command, shell im container, ssm, session manager plugin, ssmmessages, task role, debuggen, ExecuteCommandAgent, /bin/sh, Fargate-Container, In einen laufenden Container einsteigen (ECS Exec) |
| [Dateien (EFS)](ecs/dateien-efs.md) | ecs, fargate, efs, volume, mountpoints, efsVolumeConfiguration, mount target, nfs, port 2049, persistente daten, gemeinsamer speicher, ResourceInitializationError, failed to invoke EFS utils, EFS-Volume, Fargate-Task, Dateien des Containers behalten (EFS) |
| [Einmal starten](ecs/einmal-starten.md) | ecs, fargate, run-task, standalone task, einmaliger task, job, batch, migration, command override, overrides, exit code, tasks-stopped, Einmaligen, Container einmal laufen lassen (Task) |
| [Fargate Spot](ecs/fargate-spot.md) | ecs, fargate spot, FARGATE_SPOT, capacity provider, capacity provider strategy, base, weight, kosten sparen, SpotInterruption, Your Spot Task was interrupted, stopTimeout, Service, Container günstiger laufen lassen (Spot) |
| [Health Check](ecs/health-check.md) | ecs, health check, healthcheck, container health, HEALTHY, UNHEALTHY, UNKNOWN, CMD-SHELL, startPeriod, interval, retries, Task failed container health checks, wget, curl, Prüfen ob der Container gesund ist (Health Check) |
| [Hilfe: Container](ecs/hilfe-container.md) | ecs, fargate, task stoppt, stopped task, stoppedreason, stopcode, CannotPullContainerError, ResourceInitializationError, essential container exited, exit code, health check, unhealthy, service events, fehlersuche, troubleshooting, Tasks, Hilfe: Container stoppt sofort wieder |
| [Mehr Container](ecs/mehr-container.md) | ecs, service auto scaling, application auto scaling, target tracking, cpu, ECSServiceAverageCPUUtilization, desiredcount, min max, skalieren, register-scalable-target, put-scaling-policy, Mehr Container bei hoher CPU |
| [Neue Version](ecs/neue-version.md) | ecs, deployment, neues image, update-service, neue revision, task definition revision, rolling update, force-new-deployment, v2, rollout, image tauschen, ausrollen, Neue Version des Containers veröffentlichen |
| [Ohne Internet](ecs/ohne-internet.md) | ecs, fargate, privates subnetz, ohne internet, ohne nat, vpc endpoint, ecr.api, ecr.dkr, logs, s3 gateway endpoint, CannotPullContainerError, ResourceInitializationError, assignPublicIp DISABLED, Fargate-Task, Container ohne Internet laufen lassen (Endpoints) |
| [Rollback](ecs/rollback.md) | ecs, deployment circuit breaker, rollback, automatisch zurückrollen, rolloutState, FAILED, ROLLBACK_SUCCESSFUL, deploymentConfiguration, rolling update, kaputtes image, Fehlerhaftes, Bei Fehler zurück zur alten Version (Circuit Breaker) |
| [Service Connect](ecs/service-connect.md) | ecs, service connect, service discovery, namespace, cloud map, clientAliases, portName, dnsName, microservices, interner aufruf, bad address, could not resolve host, Container rufen sich mit Namen auf (Service Connect) |
| [Service erstellen](ecs/service-erstellen.md) | ecs, fargate, service, create-service, desired count, application load balancer, alb, target group, target type ip, awsvpc, security group, assign public ip, zwei az, multi az, listener, Tasks, Container mit Load Balancer (Service) |
| [Task Definition](ecs/task-definition.md) | ecs, fargate, cluster, task definition, taskdefinition, execution role, ecsTaskExecutionRole, awslogs, cloudwatch logs, port mapping, containerport, awsvpc, cpu, memory, register-task-definition, Container vorbereiten (Cluster Task Definition) |
| [Task Role](ecs/task-role.md) | ecs, fargate, task role, taskRoleArn, execution role, AccessDenied, Unable to locate credentials, ecs-tasks.amazonaws.com, s3 aus container, iam:PassRole, AWS-Dienste, Container darf auf S3 und anderes zugreifen (Task Role) |
| [Zeitplan](ecs/zeitplan.md) | ecs, geplanter task, scheduled task, cron, eventbridge scheduler, run-task, zeitplan, create-schedule, scheduler.amazonaws.com, iam:PassRole, zeitzone, Container nach Zeitplan starten |

## [ECR](ecr/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Docker Hub](ecr/aufgaben/docker-hub.md) | pull through cache, docker hub, registry-1.docker.io, ecr-pullthroughcache, access token, secret, batchimportupstreamimage, createrepository, rate limit, traefik whoami, Pull-Through-Cache, Image von Docker Hub über AWS holen |
| [ECR einfach erklärt](ecr/einfach-erklaert.md) | ecr, registry, docker, image, einfach erklärt, überblick, repository, tag, push, pull, unbekannte aufgabe |
| [Alte löschen](ecr/alte-loeschen.md) | ecr, lifecycle policy, lebenszyklus, alte images löschen, untagged, expire, imagecountmorethan, sinceimagepushed, rulepriority, aufräumen, cleanup, Alte Images automatisch löschen (Lifecycle) |
| [Anderes Konto](ecr/anderes-konto.md) | ecr, repository policy, cross-account, anderes konto, set-repository-policy, pull access denied, 403 forbidden, not authorized to perform ecr:BatchGetImage, Anderes Konto darf Images holen |
| [Automatisch erstellen](ecr/automatisch-erstellen.md) | ecr, repository creation template, create on push, CREATE_ON_PUSH, repository automatisch anlegen, vorlage, name unknown, repository does not exist, prefix, ROOT, Repository entsteht beim Hochladen von selbst |
| [Digest](ecr/digest.md) | ecr, digest, sha256, image pinnen, tag kann sich ändern, imageDigest, docker pull digest, task definition, reproduzierbar, Immer genau dasselbe Image benutzen (Digest) |
| [Hilfe: Image](ecr/hilfe-image.md) | ecr, no basic auth credentials, 403 forbidden, denied, name unknown, repository does not exist, not found, pull access denied, token expired, timeout, CannotPullContainerError, ImageTagAlreadyExistsException, exec format error, Fehlersuche, Hilfe: Image hochladen oder holen geht nicht |
| [Image hochladen](ecr/image-hochladen.md) | ecr, repository, docker push, image hochladen, tag, scan on push, tag immutability, get-login-password, docker login, registry, dockerfile, build, Eigenes Image hochladen (Push) |
| [Image kopieren](ecr/image-kopieren.md) | ecr, image kopieren, docker hub, public ecr, docker tag, docker push, imagetools create, crane, toomanyrequests, rate limit, exec format error, mirror, Registry, Fremdes Image nach AWS kopieren |
| [Image Scan](ecr/image-scan.md) | ecr, image scan, scan on push, schwachstellen, vulnerabilities, cve, findings, severity, critical, high, basic scanning, describe-image-scan-findings, Scan-Ergebnis, Images, Hat das Image Sicherheitslücken? (Scan) |
| [Images löschen](ecr/images-loeschen.md) | ecr, image löschen, batch-delete-image, untagged, tag entfernen, digest, delete-repository, RepositoryNotEmptyException, speicher aufräumen, Hand, Images löschen |
| [Inspector](ecr/inspector.md) | ecr, enhanced scanning, inspector, schwachstellen, vulnerability, cve, continuous scan, scan on push, SCAN_ELIGIBILITY_EXPIRED, put-registry-scanning-configuration, Amazon, Images laufend auf Lücken prüfen (Inspector) |
| [Intel & ARM](ecr/intel-arm.md) | ecr, multi-arch, multi-platform, arm64, amd64, graviton, buildx, manifest list, image index, exec format error, Tag, Ein Image für Intel und ARM |
| [KMS Schlüssel](ecr/kms-schluessel.md) | ecr, kms, verschlüsselung, encryption at rest, customer managed key, encryptionConfiguration, encryptionType, AES256, alias/aws/ecr, KmsException, Repository, KMS-Key, Images mit eigenem Schlüssel verschlüsseln (KMS) |
| [Replikation](ecr/replikation.md) | ecr, replication, replikation, cross-region, cross-account, andere region, disaster recovery, put-replication-configuration, repositoryFilters, PREFIX_MATCH, Images in eine andere Region kopieren (Replikation) |
| [Tags schützen](ecr/tags-schuetzen.md) | ecr, tag immutability, immutable, mutable, tags überschreiben verhindern, ImageTagAlreadyExistsException, put-image-tag-mutability, IMMUTABLE_WITH_EXCLUSION, latest, Image-Tags, Versionen dürfen nicht überschrieben werden (Tag Immutability) |
| [VPC Endpoints](ecr/vpc-endpoints.md) | ecr, vpc endpoint, privatelink, ecr.api, ecr.dkr, s3 gateway, starport-layer-bucket, endpoint policy, docker pull timeout, private dns, conflicting DNS domain, ohne internet, Images ohne Internet holen (VPC Endpoints) |

## [VPC](vpc/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Netz planen](vpc/aufgaben/netz-planen.md) | cidr berechnen, subnetting, subnetzmaske, anzahl hosts, nutzbare adressen, 5 reservierte, /26, /25, /24, main route table, haupt-routing-tabelle, network acl, http https, Netz planen nach Anzahl Geräte |
| [VPC einfach erklärt](vpc/einfach-erklaert.md) | vpc, netzwerk, einfach erklärt, überblick, subnetz, firewall, was nehme ich, vpn, unbekannte aufgabe |
| [Bastion](vpc/bastion.md) | vpc, bastion, bastion host, jump host, sprungserver, ssh, proxyjump, privates subnetz, private instanz, key pair, security group, port 22, permission denied publickey, connection timed out, SSH-Sprung, Subnetze, Über einen Zwischenserver auf private Server (Bastion) |
| [Datenbank Firewall](vpc/datenbank-firewall.md) | security group, sg, firewall, inbound rule, eingehend, source security group, sg referenz, sg-chaining, alb sg, web sg, db sg, port 80, port 443, port 3306, port 5432, least privilege, Groups, Web-, Datenbankschicht, Verweis, Nur der Webserver darf zur Datenbank (Security Group) |
| [DNS einschalten](vpc/dns-einschalten.md) | vpc, dns, enablednssupport, enablednshostnames, dns hostnames, dns resolution, dhcp, dhcp option set, domain-name, domain-name-servers, amazonprovideddns, resolv.conf, suchdomain, ntp, associate-dhcp-options, DNS-Einstellungen, Namen im Netz einschalten (DNS) |
| [Flow Logs](vpc/flow-logs.md) | flow logs, flow log, vpc flow logs, netzwerk-logs, cloudwatch logs, log group, reject, accept, traffic type, iam rolle, vpc-flow-logs.amazonaws.com, fehlersuche netzwerk, Netzverkehr aufschreiben (Flow Logs) |
| [Hilfe: Verbindung](vpc/hilfe-verbindung.md) | fehlersuche, troubleshooting, nicht erreichbar, timeout, connection refused, verbindung verweigert, 403, security group, nacl, route table, internet gateway, öffentliche ip, ssm offline, reachability analyzer, Instanz, Prüfreihenfolge, Hilfe: Server ist nicht erreichbar |
| [IPv6](vpc/ipv6.md) | vpc, ipv6, dual stack, egress-only internet gateway, eigw, ::/0, /56, /64, ipv6 cidr, privates subnetz ipv6, create-egress-only-internet-gateway, associate-vpc-cidr-block, there are existing ipv6 routes, IPv6 im Netz einschalten |
| [NAT Gateway](vpc/nat-gateway.md) | nat gateway, nat, private subnet, privates subnetz, elastic ip, eip, route table, 0.0.0.0/0, ausgehend internet, outbound, ssm agent, dnf install, available, Subnetze, Internet für private Server (NAT Gateway) |
| [NAT Instanz](vpc/nat-instanz.md) | vpc, nat, nat instance, nat-instanz, nat gateway ersetzen, source destination check, sourcedestcheck, iptables, masquerade, ip_forward, privates subnetz, internet, kosten sparen, modify-instance-attribute, replace-route, Internet für private Server günstig (NAT-Instanz) |
| [Network ACL](vpc/network-acl.md) | network acl, nacl, acl, subnetz firewall, stateless, ephemeral ports, rule number, deny, allow, inbound, outbound, 1024-65535, ip sperren, Firewall für ein ganzes Subnetz (Network ACL) |
| [Netz erstellen](vpc/netz-erstellen.md) | vpc, eigene vpc, subnet, subnetz, public subnet, private subnet, internet gateway, igw, route table, routing, availability zone, az, dns hostnames, map public ip, 0.0.0.0/0, Eigenes Netz erstellen (VPC mit Subnetzen) |
| [Netz löschen](vpc/netz-loeschen.md) | vpc, löschen, aufräumen, delete-vpc, dependencyviolation, has dependencies and cannot be deleted, netzwerkkarte, eni, subnet, route table, internet gateway, skript, cleanup, Reihenfolge, Ganzes Netz löschen (VPC) |
| [Peering](vpc/peering.md) | vpc peering, peering connection, pcx, zwei vpcs verbinden, accept, route table, peer vpc, cidr überlappung, nicht transitiv, security group peer, private ip, Zwei Netze verbinden (Peering) |
| [Prefix List](vpc/prefix-list.md) | vpc, prefix list, managed prefix list, pl-, ip-liste, security group, cloudfront origin-facing, com.amazonaws.global.cloudfront.origin-facing, max entries, rulespersecuritygrouplimitexceeded, create-managed-prefix-list, Route, Table, Liste von IP-Adressen wiederverwenden (Prefix List) |
| [Transit Gateway](vpc/transit-gateway.md) | vpc, transit gateway, tgw, attachment, vpc verbinden, hub, route table, propagation, association, tgw-attach, incorrectstate, create-transit-gateway, create-transit-gateway-vpc-attachment, Zwei, VPCs, Mehrere Netze verbinden (Transit Gateway) |
| [Verbindung prüfen](vpc/verbindung-pruefen.md) | vpc, reachability analyzer, network insights, erreichbarkeit, verbindung prüfen, security group blockiert, route fehlt, nacl, eni_sg_rules_mismatch, no_route_to_destination, subnet_acl_restriction, start-network-insights-analysis, Finden was die Verbindung blockiert (Reachability Analyzer) |
| [VPC Endpoints](vpc/vpc-endpoints.md) | vpc endpoint, gateway endpoint, interface endpoint, privatelink, s3 endpoint, ssm, ssmmessages, ec2messages, session manager, private dns, ohne internet, kein nat, endpoint sg, port 443, S3 und AWS-Dienste ohne Internet (VPC Endpoints) |

## [Route 53](route53/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [1 Einträge](route53/aufgaben/1-eintraege.md) | hosted zone, a record, cname, www, mx, mailserver, priorität, txt, verifizierung, apex, zonenspitze, dig, subdomain, DNS-Einträge, Übung 1: Vier einfache Einträge |
| Üben: [2 Bäckerei](route53/aufgaben/2-baeckerei.md) | subdomain, a record, ttl, cname, mx, spf, txt, srv, mailserver, telefon, sip, udp, DNS, Übung 2: Bäckerei mit Mail und Telefon |
| Üben: [3 Arztpraxis](route53/aufgaben/3-arztpraxis.md) | apex, zonenspitze, mx, mailanbieter, spf include, dkim, _domainkey, dmarc, _dmarc, txt, cname, leerer name, DNS, Übung 3: Arztpraxis mit Mail beim Anbieter |
| Üben: [4 Festival](route53/aufgaben/4-festival.md) | aaaa, ipv6, wildcard, sternchen, zwei ip adressen, caa, zertifikat, acm, keine mail, null spf, subdomain, DNS, Übung 4: Festival mit zwei Servern |
| Üben: [5 Fehler](route53/aufgaben/5-fehler.md) | fehlersuche, cname falsch, mx reihenfolge, spf doppelt, softfail, srv name, ttl, datensatzname, nicht berechtigt, DNS-Fehlersuche, Velokurier, Übung 5: Sieben Fehler finden |
| [Route 53 einfach erklärt](route53/einfach-erklaert.md) | route53, dns, einfach erklärt, überblick, welcher eintrag, welches routing, hosted zone, unbekannte aufgabe |
| [Alias](route53/alias.md) | route53, alias, alias record, a record alias, alb, load balancer, cloudfront, distribution, zone apex, canonicalhostedzoneid, z2fdtndataqyw2, evaluate target health, cname, dns, Alias-Record, Domain auf Load Balancer oder CloudFront zeigen (Alias) |
| [Anfragen loggen](route53/anfragen-loggen.md) | route53, query logging, dns log, abfragen protokollieren, cloudwatch logs, us-east-1, resource policy, resolver query logging, vpc dns log, insufficientcloudwatchlogsresourcepolicy, create-query-logging-config, DNS-Abfragen, Alle DNS-Anfragen aufschreiben (Query Logging) |
| [DNS Einträge](route53/dns-eintraege.md) | route53, dns, a record, cname, mx, txt, spf, srv, datensatzname, datensatz erstellen, subdomain, changeresourcerecordsets, not authorized, nicht berechtigt, mail1, mail2, sip, www, DNS-Einträge machen (Webseite Mail Telefon) |
| [Failover](route53/failover.md) | route53, health check, failover, failover routing, primary, secondary, active-passive, set identifier, healthcheckid, evaluate target health, dns failover, zweite region, ausfallsicherheit, route53_healthchecks, Failover-Routing, Primary/Secondary, Bei Ausfall auf Ersatz wechseln (Failover) |
| [Hilfe: DNS](route53/hilfe-dns.md) | route53, fehlersuche, dns, nxdomain, servfail, name or service not known, could not resolve host, falsche ip, alte ip, dig, nslookup, name server, private hosted zone, ttl, cache, DNS-Name, Hilfe: Name wird nicht gefunden |
| [Interne Zone](route53/interne-zone.md) | route53, private hosted zone, privat gehostete zone, mehrere vpcs, vpc verknüpfen, associate-vpc-with-hosted-zone, anderes konto, cross account, create-vpc-association-authorization, notauthorizedexception, interner name, nxdomain, Interne Namen in mehreren Netzen (Private Hosted Zone) |
| [Mehrere Adressen](route53/mehrere-adressen.md) | route53, multivalue, multivalue answer, mehrere ips, health check, dns round robin, lastverteilung ohne load balancer, multivalueanswer, setidentifier, acht records, Mehrere Adressen nur gesunde (Multivalue) |
| [Nach Land](route53/nach-land.md) | route53, geolocation, geo routing, land, kontinent, countrycode, continentcode, default record, schweiz, ch, eu, sprache, test-dns-answer, edns0, noerror ohne antwort, Je nach Land andere Adresse (Geolocation) |
| [Name Server](route53/name-server.md) | route53, registrar, domain extern, name server, nameserver umstellen, ns, zonendatei importieren, zone file, bind, dnssec, ds record, servfail, dns umzug, whois, Gekaufte Domain zu AWS bringen (Name Server) |
| [Prozent (Weighted)](route53/prozent-weighted.md) | route53, weighted, weighted routing, gewichtet, gewicht, weight, setidentifier, prozent, canary, blue green, neue version testen, lastverteilung dns, invalidchangebatch, change-resource-record-sets, Verkehr, Besucher nach Prozent aufteilen (Weighted) |
| [Resolver](route53/resolver.md) | route53, resolver, vpc resolver, inbound endpoint, outbound endpoint, forwarding rule, hybrid dns, on-premises, firmennetz, vpn, weiterleitung, port 53, create-resolver-endpoint, create-resolver-rule, Endpoints, DNS zwischen Firma und AWS verbinden (Resolver) |
| [Schnellste Region](route53/schnellste-region.md) | route53, latency, latency routing, latenz, region, schnellste region, multi region, setidentifier, zwei regionen, alb, alias, evaluatetargethealth, invalidchangebatch, Benutzer, Besucher zur schnellsten Region schicken (Latency) |
| [Subdomain abgeben](route53/subdomain-abgeben.md) | route53, subdomain, delegieren, delegation, ns record, name server, eigene zone, anderes konto, dev.example.com, nxdomain, hosted zone, parent zone, Subdomain jemand anderem geben (Delegieren) |
| [TTL senken](route53/ttl-senken.md) | route53, ttl, time to live, umzug, migration, dns cache, neue ip, schnell umschalten, alte ip bleibt, 300, 60, 172800, ns ttl, Vor einem Umzug: Wartezeit senken (TTL) |
| [Zone erstellen](route53/zone-erstellen.md) | route53, route 53, hosted zone, public hosted zone, private hosted zone, a record, a-eintrag, dns, record, ttl, change-resource-record-sets, upsert, name server, ns, vpc dns, A-Record, Zone erstellen und Name auf IP zeigen (Hosted Zone) |
| [Zone kopieren](route53/zone-kopieren.md) | route53, export, backup, sichern, zone kopieren, zone migrieren, anderes konto, jq, list-resource-record-sets, change-batch, import, zonendatei, Hosted, Zone sichern und kopieren |

## [CloudFront](cloudfront/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [HTTPS Webseite](cloudfront/aufgaben/https-webseite.md) | cloudfront, s3, https erzwingen, redirect http to https, default root object, index.html, kontaktseite, statische webseite, oac, acm, zertifikat, us-east-1, Webseite weltweit und nur mit HTTPS |
| [CloudFront einfach erklärt](cloudfront/einfach-erklaert.md) | cloudfront, cdn, einfach erklärt, überblick, distribution, origin, behavior, was nehme ich, unbekannte aufgabe |
| [Access Logs](cloudfront/access-logs.md) | cloudfront, access logs, standard logging, standard logging v2, zugriffe protokollieren, s3, log delivery, put-delivery-source, put-delivery-destination, create-delivery, delivery.logs.amazonaws.com, us-east-1, Alle Besuche aufschreiben (Logs nach S3) |
| [Cache leeren](cloudfront/cache-leeren.md) | cloudfront, invalidation, invalidierung, cache leeren, cache löschen, alte version, neue inhalte, create-invalidation, paths, wildcard, /*, Alte Seite wird noch gezeigt: Cache leeren |
| [Cache Zeit](cloudfront/cache-zeit.md) | cloudfront, cache policy, ttl, min ttl, default ttl, max ttl, cache-control, max-age, x-cache, hit from cloudfront, miss, cache key, query string, cachingoptimized, cachingdisabled, Wie lange Inhalte gespeichert bleiben (Cache TTL) |
| [Eigene Domain](cloudfront/eigene-domain.md) | cloudfront, eigene domain, custom domain, alternate domain name, cname, alias, acm, zertifikat, us-east-1, sni-only, route 53, alias record, a record, aaaa, Z2FDTNDATAQYW2, https, ACM-Zertifikat, Distribution, Eigenen Namen für CloudFront benutzen |
| [Ersatz Origin](cloudfront/ersatz-origin.md) | cloudfront, origin group, origin failover, zweiter bucket, ausfallsicherheit, primary, secondary, statuscodes, 500, 502, 503, 504, hochverfügbar, zweite region, Bei Ausfall Ersatzquelle benutzen (Origin Failover) |
| [Fehlerseite](cloudfront/fehlerseite.md) | cloudfront, fehlerseite, error page, custom error response, 404, 403, 503, accessdenied, error caching minimum ttl, single page app, index.html, customerrorresponses, Fehlerseiten, Eigene Fehlerseite zeigen (404) |
| [Hilfe: CloudFront](cloudfront/hilfe-cloudfront.md) | cloudfront, 403, 502, 504, accessdenied, access denied, bad gateway, gateway timeout, the request could not be satisfied, error from cloudfront, oac, signed url, nons3origindnserror, fehlersuche, Hilfe: CloudFront meldet 403 502 oder 504 |
| [Länder sperren](cloudfront/laender-sperren.md) | cloudfront, geo restriction, geoblocking, geographic restrictions, land sperren, whitelist, blacklist, allow list, block list, 403, country, schweiz, ch, Länder sperren oder erlauben |
| [Mit Loadbalancer](cloudfront/mit-loadbalancer.md) | cloudfront, alb, load balancer, custom origin, distribution, prefix list, com.amazonaws.global.cloudfront.origin-facing, custom header, x-origin-verify, direkter zugriff sperren, cachingdisabled, allviewer, 502, 504, Application, CloudFront vor einen Load Balancer stellen |
| [Privates S3](cloudfront/privates-s3.md) | cloudfront, distribution, cdn, oac, origin access control, s3 origin, privat, bucket policy, aws:sourcearn, default root object, index.html, cache policy, redirect-to-https, custom error response, CloudFront vor einen privaten S3-Bucket stellen (OAC) |
| [Sicherheits Header](cloudfront/sicherheits-header.md) | cloudfront, response headers policy, security headers, hsts, strict-transport-security, content-security-policy, csp, x-frame-options, x-content-type-options, referrer-policy, cors, securityheaderspolicy, Sicherheits-Header mitschicken |
| [Signed URL](cloudfront/signed-url.md) | cloudfront, signed url, signierte url, key group, public key, trusted key group, ablaufzeit, privater download, accessdenied, key-pair-id, aws cloudfront sign, openssl, URLs, Datei nur mit geheimem Link öffnen (Signed URL) |
| [Startseite](cloudfront/startseite.md) | cloudfront, default root object, index.html, unterordner, subdirectory, accessdenied, 403 auf startseite, ordner, url rewrite, cloudfront function, invaliddefaultrootobject, Unterordnern, Startseite festlegen (index.html) |
| [Umleitung](cloudfront/umleitung.md) | cloudfront, cloudfront functions, function, redirect, umleitung, 301, 302, www, viewer request, javascript, cloudfront-js-2.0, publish, functionassociations, functioninuse, URLs, Alte Adresse auf neue umleiten (Function) |
| [Webseite & API](cloudfront/webseite-api.md) | cloudfront, zwei origins, behavior, cache behavior, path pattern, /api/*, s3 und alb, mehrere ziele, reihenfolge, precedence, pfad, routing, Load, Balancer, Webseite und API unter einer Adresse |

## [Certificate Manager (ACM)](acm/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Ohne Domain](acm/aufgaben/ohne-domain.md) | zertifikat importieren, import certificate, selbstsigniert, self-signed, openssl, pem, private key, https listener, ohne domain, 443, HTTPS ohne eigene Domain |
| [ACM einfach erklärt](acm/einfach-erklaert.md) | acm, certificate manager, zertifikat, https, einfach erklärt, überblick, was nehme ich, welche region, unbekannte aufgabe |
| [Ablauf Alarm](acm/ablauf-alarm.md) | acm, ablauf, expiry, DaysToExpiry, AWS/CertificateManager, alarm, sns, mail, zertifikat läuft ab, put-metric-alarm, INSUFFICIENT_DATA, Zertifikats, Alarm bevor ein bestimmtes Zertifikat abläuft |
| [Ablauf Meldung](acm/ablauf-meldung.md) | acm, eventbridge, ACM Certificate Approaching Expiration, ACM Certificate Expired, Renewal Action Required, aws.acm, DaysBeforeExpiry, put-account-configuration, sns, mail, ablauf, Zertifikate, Meldung bevor irgendein Zertifikat abläuft |
| [API Zertifikat](acm/api-zertifikat.md) | acm, api gateway, custom domain name, regional, edge-optimized, region, zertifikat tauschen, update-domain-name, create-domain-name, tls 1.2, AWSServiceRoleForAPIGateway, Zertifikat bei einer API benutzen |
| [Aussteller (CAA)](acm/aussteller-caa.md) | caa, certification authority authorization, issue, issuewild, amazon.com, amazontrust.com, CAA error, one or more domain names have failed validation, dig, zertifikat failed, CAA-Eintrag, Festlegen wer Zertifikate ausstellen darf (CAA) |
| [CloudFront Zertifikat](acm/cloudfront-zertifikat.md) | acm, cloudfront, us-east-1, n. virginia, zertifikat fehlt in auswahl, falsche region, viewer certificate, custom ssl certificate, InvalidViewerCertificate, zweite region, Zertifikat für CloudFront holen |
| [Fremdes DNS](acm/fremdes-dns.md) | acm, cname, fremder dns, externer provider, registrar, godaddy, infomaniak, cloudflare, dns validierung, export to csv, doppelter domainname, unterstrich, pending validation, Route, Zertifikat bestätigen wenn DNS nicht bei AWS liegt |
| [Hilfe: Zertifikat](acm/hilfe-zertifikat.md) | acm, pending validation, validation timed out, failed, hängt, wartet, cname, ns, delegation, private hosted zone, caa, 72 stunden, create records in route 53 fehlt, Fehlersuche, Hilfe: Zertifikat wird nicht fertig (Pending validation) |
| [Mail Bestätigung](acm/mail-bestaetigung.md) | acm, email validation, e-mail validierung, eingestellt, deprecated, admin@, postmaster@, wechsel auf dns, update-certificate-options, list-certificate-domain-validations, resend-validation-email, No Available Contacts, Zertifikat per E-Mail bestätigen |
| [Mit Vorlage](acm/mit-vorlage.md) | acm, cloudformation, AWS::CertificateManager::Certificate, DomainValidationOptions, HostedZoneId, CREATE_IN_PROGRESS, stack hängt, automatisch validieren, Zertifikat mit einer Vorlage erstellen (CloudFormation) |
| [Wildcard](acm/wildcard.md) | acm, wildcard, stern, *.example.com, san, subject alternative name, mehrere domains, apex, request-certificate, dns validierung, cname, InvalidChangeBatch, Wildcard-Zertifikat, Ein Zertifikat für viele Namen (Wildcard) |
| [Zertifikat erneuern](acm/zertifikat-erneuern.md) | acm, reimport, import-certificate, importiert, imported, ablauf, erneuern, gleiche arn, openssl, pem, private key, zertifikatskette, chain, fileb, Importiertes, Selbst hochgeladenes Zertifikat erneuern |
| [Zertifikat holen](acm/zertifikat-holen.md) | acm, certificate manager, zertifikat, certificate, tls, ssl, https, dns validierung, dns validation, cname, route 53, us-east-1, pending validation, issued, Zertifikat für HTTPS holen |
| [Zertifikat löschen](acm/zertifikat-loeschen.md) | acm, löschen, ResourceInUseException, in use, InUseBy, delete-certificate, listener, distribution, custom domain, zertifikat lässt sich nicht löschen, Verwendung, Zertifikat lässt sich nicht löschen |
| [Zertifikat suchen](acm/zertifikat-suchen.md) | acm, suchen, liste, InUseBy, in use, verwendung, search-certificates, list-certificates, zertifikat fehlt, alle regionen, unbenutzt, ecdsa wird nicht angezeigt, Wo wird ein Zertifikat benutzt? |
| [Zertifikat tauschen](acm/zertifikat-tauschen.md) | acm, alb, load balancer, zertifikat wechseln, change default, default certificate, modify-listener, sni, listener certificate, altes zertifikat wird noch ausgeliefert, ohne unterbruch, Zertifikat am Load Balancer austauschen |

## [API Gateway](api-gateway/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Daten API](api-gateway/aufgaben/daten-api.md) | api, crud, http api, routen, put, get, delete, items, lambda, dynamodb, serverless, routekey, internal server error, API zum Speichern Lesen und Löschen |
| [API Gateway einfach erklärt](api-gateway/einfach-erklaert.md) | api gateway, api, einfach erklärt, überblick, http api oder rest api, route, stage, welcher schutz, unbekannte aufgabe |
| [Access Logs](api-gateway/access-logs.md) | access log, logging, cloudwatch logs, log group, $context, integrationErrorMessage, cloudwatchRoleArn, CloudWatch Logs role ARN must be set, execution logging, wer hat aufgerufen, Alle Aufrufe der API aufschreiben (Access Logs) |
| [Anfragen bremsen](api-gateway/anfragen-bremsen.md) | throttling, rate limit, burst, 429, Too Many Requests, drosseln, begrenzen, ThrottlingRateLimit, ThrottlingBurstLimit, stage, route, überlast, Zu viele Anfragen bremsen (Throttling) |
| [Anmeldung (Cognito)](api-gateway/anmeldung-cognito.md) | jwt, cognito, user pool, app client, access token, bearer, issuer, audience, 401 unauthorized, www-authenticate, invalid_token, login, initiate-auth, Authorizer, Benutzer müssen sich an der API anmelden (Cognito) |
| [API Key](api-gateway/api-key.md) | api key, usage plan, x-api-key, quota, throttle, rate, burst, 403 forbidden, 429, Limit Exceeded, apiKeyRequired, kontingent, kunde, API mit Schlüssel und Limit pro Kunde (API Key) |
| [API Queue](api-gateway/api-queue.md) | sqs, SQS-SendMessage, first-class integration, ohne lambda, aws service integration, integration-subtype, credentials-arn, queue, entkoppeln, MessageBody, API legt Anfragen direkt in eine Queue |
| [Canary](api-gateway/canary.md) | stage variable, stageVariables, canary, canary release, percentTraffic, stageVariableOverrides, promote canary, schrittweise ausrollen, neue version testen, lambda alias, Stage-Variablen, Neue API-Version zuerst für wenige (Canary) |
| [CORS](api-gateway/cors.md) | cors, Access-Control-Allow-Origin, preflight, options, blocked by cors policy, Cross-Origin Request Blocked, enable cors, mock, gateway response, browser fehler, HTTP, REST, Webseite darf die API aufrufen (CORS) |
| [Eigene Domain](api-gateway/eigene-domain.md) | custom domain name, eigene domain, api.example.com, api mapping, base path, alias record, regional, zertifikat, disable execute-api endpoint, 403, 404, HTTP, API unter eigenem Namen erreichbar machen |
| [Eingaben prüfen](api-gateway/eingaben-pruefen.md) | request validation, request validator, model, json schema, 400 bad request, Invalid request body, Missing required request parameters, pflichtfeld, eingabe prüfen, Anfrage, Falsche Eingaben an die API abweisen (Model) |
| [Feste Antwort](api-gateway/feste-antwort.md) | mock, mock integration, ohne lambda, feste antwort, platzhalter, health check, statusCode, mapping template, put-integration-response, integration response, Mock-Integration, Backend, API gibt eine feste Antwort (Mock) |
| [Hilfe: API](api-gateway/hilfe-api.md) | 403 forbidden, Missing Authentication Token, 500 internal server error, 502 bad gateway, 504 endpoint request timed out, 401, 404, 429, Malformed Lambda proxy response, add-permission, Fehlersuche, Hilfe: API meldet 403 500 oder 502 |
| [HTTP API](api-gateway/http-api.md) | api gateway, http api, apigatewayv2, lambda integration, route, GET, POST, cors, $default stage, auto deploy, invoke url, payload format 2.0, routeKey, 403, 500, Lambda-Integration, Routen, GET/POST, Einfache API mit einer Funktion dahinter (HTTP API) |
| [IAM Zugang](api-gateway/iam-zugang.md) | iam authorization, AWS_IAM, sigv4, signieren, execute-api:Invoke, 403 forbidden, Missing Authentication Token, curl aws-sigv4, rolle darf api aufrufen, Nur AWS-Benutzer dürfen die API aufrufen (IAM) |
| [Lambda Authorizer](api-gateway/lambda-authorizer.md) | lambda authorizer, custom authorizer, token prüfen, isAuthorized, simple response, authorizer payload format 2.0, 401 unauthorized, 403 forbidden, 500, authorizerResultTtlInSeconds, Zugang zur API selber prüfen (Lambda Authorizer) |
| [REST API](api-gateway/rest-api.md) | api gateway, rest api, resource, ressource, method, methode, lambda proxy, AWS_PROXY, deployment, stage, prod, invoke url, 502 bad gateway, enable cors, test-invoke-method, Methoden, GET/POST, Lambda-Proxy, API mit mehr Funktionen erstellen (REST API) |

## [S3](s3/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Datei zurückholen](s3/aufgaben/datei-zurueckholen.md) | versioning, versionierung, delete marker, löschmarkierung, wiederherstellen, alte version, versionen anzeigen, versehentlich gelöscht, Gelöschte Datei zurückholen |
| [S3 einfach erklärt](s3/einfach-erklaert.md) | s3, einfach erklärt, überblick, bucket, speicher, dateien ablegen, was nehme ich, unbekannte aufgabe |
| [Access Logs](s3/access-logs.md) | s3, server access logging, access logs, zugriffsprotokoll, wer hat zugegriffen, logging.s3.amazonaws.com, target bucket, put-bucket-logging, InvalidTargetBucketForLogging, Wer hat auf den Bucket zugegriffen? (Access Logs) |
| [Anderes Konto](s3/anderes-konto.md) | s3, cross-account, anderes konto, fremdes konto, kontoübergreifend, bucket policy, principal, AccessDenied, kms:Decrypt, bucket owner enforced, AWS-Konto, Bucket für ein anderes Konto freigeben |
| [Bucket erstellen](s3/bucket-erstellen.md) | s3, bucket, privat, block public access, versioning, versionierung, default encryption, sse-kms, kms, bucket key, verschlüsselung, create-bucket, Privaten Bucket erstellen (Versionen Verschlüsselung) |
| [Bucket löschen](s3/bucket-loeschen.md) | s3, bucket löschen, bucket leeren, empty bucket, BucketNotEmpty, versionen löschen, delete marker, versioning, list-object-versions, delete-objects, rb force, multipart, Bucket löschen auch mit alten Versionen |
| [CORS](s3/cors.md) | s3, cors, cross-origin, browser, javascript, fetch, upload aus webseite, allowed origins, preflight, options, Access-Control-Allow-Origin, CORS is not enabled for this bucket, This CORS request is not allowed, put-bucket-cors, Andere Webseite darf Dateien laden (CORS) |
| [Datei Auslöser](s3/datei-ausloeser.md) | s3, event notification, ereignis, objectcreated, trigger, lambda, sqs, queue, präfix, suffix, add-permission, queue policy, put-bucket-notification-configuration, Bei neuer Datei etwas starten (Event) |
| [HTTPS erzwingen](s3/https-erzwingen.md) | s3, bucket policy, https, tls, http verbieten, aws:SecureTransport, encryption in transit, verschlüsselung unterwegs, deny, AccessDenied, put-bucket-policy, s3-bucket-ssl-requests-only, Bucket nur mit HTTPS erlauben |
| [Lifecycle](s3/lifecycle.md) | s3, lifecycle, lebenszyklus, transition, glacier, standard-ia, expiration, ablauf, noncurrent version, alte versionen, multipart, präfix, kosten, Lifecycle-Regel, Übergang, Alte Dateien automatisch löschen oder verschieben (Lifecycle) |
| [Object Lock](s3/object-lock.md) | s3, object lock, worm, retention, aufbewahrung, governance, compliance, legal hold, löschschutz, ransomware, unveränderbar, bypass-governance-retention, put-object-lock-configuration, AccessDenied, Dateien gegen Löschen sperren (Object Lock) |
| [Ordner hochladen](s3/ordner-hochladen.md) | s3, sync, aws s3 sync, ordner hochladen, ordner herunterladen, abgleichen, spiegeln, backup, delete, dryrun, exclude, include, exact-timestamps, Bucket, Ganzen Ordner hochladen (Sync) |
| [Ordner veröffentlichen](s3/ordner-veroeffentlichen.md) | s3, öffentlich, public read, public access, block public access, bucket policy, präfix, ordner freigeben, anonym lesen, AccessDenied, 403, BlockPublicPolicy, RestrictPublicBuckets, Nur einen Ordner öffentlich machen |
| [Presigned URL](s3/presigned-url.md) | s3, presigned url, presign, vorsigniert, temporärer link, download link, teilen, share, expires-in, ablaufzeit, privat, getobject, Objekt, Link der nach einer Zeit abläuft (Presigned URL) |
| [Replikation](s3/replikation.md) | s3, replikation, replication, crr, srr, cross-region, zweiter bucket, kopie, replication rule, iam rolle, versioning, replicationstatus, delete marker, Dateien automatisch in zweiten Bucket kopieren (Replikation) |
| [Speicherklasse](s3/speicherklasse.md) | s3, storage class, speicherklasse, standard-ia, one zone-ia, intelligent-tiering, glacier, deep archive, archiv, restore, wiederherstellen, kosten sparen, InvalidObjectState, restore-object, Günstiger speichern (Speicherklasse) |
| [Webseite](s3/webseite.md) | s3, static website hosting, statische webseite, website endpoint, index document, index.html, error document, öffentlich, public read, bucket policy, block public access, s3-website, Webseite direkt aus S3 zeigen |

## [RDS](rds/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Lesekopie](rds/aufgaben/lesekopie.md) | read replica, lesereplikat, leselast, nur lesen, replikation, multi-az unterschied, backup retention, replica lag, promote, Datenbank mit einer Kopie entlasten |
| [RDS einfach erklärt](rds/einfach-erklaert.md) | rds, datenbank, einfach erklärt, überblick, multi-az oder read replica, aurora, snapshot, backup, welche datenbank, unbekannte aufgabe |
| [Aurora](rds/aurora.md) | aurora, aurora cluster, aurora postgresql, aurora mysql, serverless v2, acu, writer, reader, cluster endpoint, reader endpoint, failover, db.serverless, create-db-cluster, Aurora-Cluster, Aurora-Datenbank erstellen |
| [Ausfall testen](rds/ausfall-testen.md) | rds, failover, multi-az, reboot with failover, force-failover, standby, ausfallzeit, downtime messen, events, multi-az instance failover completed, availability zone wechsel, endpoint, Multi-AZ-Failover, Ausfall der Datenbank testen (Failover) |
| [Daten laden](rds/daten-laden.md) | rds, dump, import, migration, sql datei, pg_dump, psql, pg_restore, mysqldump, mysql, datenbank umziehen, daten laden, createdb, must be owner, access denied super, PostgreSQL, Daten in die Datenbank laden (Dump) |
| [Datenbank Logs](rds/datenbank-logs.md) | rds, logs, cloudwatch logs, log exports, postgresql log, slow query log, slowquery, langsame abfragen, error log, enable-log-types, log_min_duration_statement, cloudwatch-logs-export-configuration, Datenbank-Logs, Logs der Datenbank ansehen (CloudWatch) |
| [Datenbank vergrössern](rds/datenbank-vergroessern.md) | rds, scale up, instance class, instanzklasse, grösser machen, speicher vergrössern, allocated storage, storage autoscaling, max-allocated-storage, gp3, storage-optimization, storage-full, PendingModifiedValues, Datenbank grösser machen |
| [IAM Anmeldung](rds/iam-anmeldung.md) | rds, iam authentication, iam db auth, ohne passwort, token, rds-db:connect, rds_iam, AWSAuthenticationPlugin, generate-db-auth-token, PAM authentication failed, Mit, Ohne Passwort an der Datenbank anmelden (IAM) |
| [Multi AZ](rds/multi-az.md) | rds, create database, postgresql, mysql, multi-az, standby, private subnetze, public access no, manage master credentials, secrets manager, verschlüsselung, kms, db instance, create-db-instance, RDS-Datenbank, Passwort, Ausfallsichere Datenbank erstellen (Multi-AZ) |
| [Nachträglich verschlüsseln](rds/nachtraeglich-verschluesseln.md) | rds, verschlüsselung, encryption at rest, storage encrypted, kms, unverschlüsselt, nachträglich, snapshot, kms key wechseln, restore-db-instance-from-db-snapshot, aws/rds, Unverschlüsselte, Bestehende Datenbank verschlüsseln |
| [Netz vorbereiten](rds/netz-vorbereiten.md) | rds, db subnet group, subnetzgruppe, private subnetze, zwei az, security group, sg-referenz, nur von app-sg, port 5432, port 3306, postgresql, mysql, datenbank netzwerk, Netz und Firewall für die Datenbank vorbereiten |
| [Parameter Group](rds/parameter-group.md) | rds, parameter group, db parameter group, datenbank einstellung, max_connections, log_min_duration_statement, statisch, dynamisch, static, dynamic, pending-reboot, neustart, family, modify-db-parameter-group, Werte, Einstellungen der Datenbank ändern (Parameter Group) |
| [RDS Proxy](rds/rds-proxy.md) | rds proxy, lambda, connection pool, verbindungen, too many connections, remaining connection slots, create-db-proxy, register-db-proxy-targets, iam auth, PENDING_PROXY_CAPACITY, rds-db:connect, pg8000, Datenbank, Zu viele Verbindungen: RDS Proxy davor |
| [Snapshot](rds/snapshot.md) | rds, snapshot, db snapshot, backup, sicherung, restore, wiederherstellen, restore from snapshot, neue instanz, create-db-snapshot, restore-db-instance-from-db-snapshot, Manuellen, Datenbank von Hand sichern (Snapshot) |
| [TLS erzwingen](rds/tls-erzwingen.md) | rds, tls, ssl, verschlüsselte verbindung, encryption in transit, rds.force_ssl, require_secure_transport, sslmode, verify-full, global-bundle.pem, zertifikat, no pg_hba.conf entry, error 3159, Datenbank, Nur verschlüsselte Verbindungen erlauben (TLS) |
| [Verbinden](rds/verbinden.md) | rds, verbindung testen, connect, ec2, psql, mysql client, endpoint, port 5432, port 3306, secrets manager, get-secret-value, session manager, timeout, security group, verification, RDS-Datenbank, Vom Server auf die Datenbank verbinden |
| [Zurücksetzen](rds/zuruecksetzen.md) | rds, automated backups, automatische sicherung, backup retention period, aufbewahrung, pitr, point-in-time, zeitpunkt wiederherstellen, LatestRestorableTime, restore-db-instance-to-point-in-time, Point-in-Time-Restore, Datenbank auf eine frühere Uhrzeit zurücksetzen |

## [DynamoDB](dynamodb/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Bestellungen finden](dynamodb/aufgaben/bestellungen-finden.md) | query statt scan, gsi, global secondary index, partition key, sort key, bestellungen, kunde, status, begins_with, projection, Tabelle, Alle Bestellungen eines Kunden finden |
| [DynamoDB einfach erklärt](dynamodb/einfach-erklaert.md) | dynamodb, nosql, tabelle, einfach erklärt, überblick, partition key, sort key, query oder scan, welche einstellung, unbekannte aufgabe |
| [Ablaufzeit (TTL)](dynamodb/ablaufzeit-ttl.md) | dynamodb, ttl, time to live, ablauf, ablaufzeit, expiration, epoch, unix zeit, sekunden, update-time-to-live, describe-time-to-live, automatisch löschen, session, Items, Alte Einträge automatisch löschen (TTL) |
| [Backup](dynamodb/backup.md) | dynamodb, backup, on-demand backup, sicherung, restore, wiederherstellen, create-backup, restore-table-from-backup, TableAlreadyExistsException, BackupInUseException, Tabelle von Hand sichern (Backup) |
| [CSV Import](dynamodb/csv-import.md) | dynamodb, import from s3, csv, import-table, daten importieren, migration, neue tabelle, ItemValidationError, /aws-dynamodb/imports, header, trennzeichen, CSV-Datei in eine Tabelle laden (Import) |
| [Einträge bearbeiten](dynamodb/eintraege-bearbeiten.md) | dynamodb, item, put-item, get-item, query, scan, update-item, delete-item, batch-write-item, key-condition-expression, begins_with, gsi abfragen, expression-attribute-names, reserved word, condition-expression, Items, Einträge anlegen suchen ändern löschen |
| [Gateway Endpoint](dynamodb/gateway-endpoint.md) | dynamodb, gateway endpoint, vpc endpoint, privat, ohne nat, ohne internet, aws:SourceVpce, resource-based policy, ressourcenrichtlinie, route table, prefix list, put-resource-policy, explicit deny, Tabelle nur aus dem eigenen Netz erreichbar (Gateway Endpoint) |
| [JSON laden](dynamodb/json-laden.md) | dynamodb, batch-write-item, batch write, viele items, json datei, daten laden, testdaten, seed, UnprocessedItems, batch_writer, boto3, 25 items, float types are not supported, JSON-Datei, Viele Einträge auf einmal laden (JSON) |
| [Kapazität](dynamodb/kapazitaet.md) | dynamodb, kapazität, capacity mode, on-demand, provisioned, billing mode, PAY_PER_REQUEST, rcu, wcu, auto scaling, throttling, ProvisionedThroughputExceededException, application-autoscaling, Zwischen, Bezahlen pro Zugriff oder fest (On-demand Provisioned) |
| [Nicht überschreiben](dynamodb/nicht-ueberschreiben.md) | dynamodb, condition expression, bedingtes schreiben, conditional write, attribute_not_exists, überschreiben verhindern, optimistic locking, version, ConditionalCheckFailedException, the conditional request failed, Nur, Vorhandenes nicht überschreiben (Bedingung) |
| [S3 Export](dynamodb/s3-export.md) | dynamodb, export to s3, export-table-to-point-in-time, daten exportieren, sicherung nach s3, json.gz, athena, incremental export, PointInTimeRecoveryUnavailableException, pitr, Tabelle nach S3 kopieren (Export) |
| [Streams](dynamodb/streams.md) | dynamodb, streams, stream, change data capture, new and old images, stream view type, latest stream arn, shard, get-records, lambda trigger, event source mapping, starting position, Bei Änderung in der Tabelle etwas starten (Streams) |
| [Tabelle erstellen](dynamodb/tabelle-erstellen.md) | dynamodb, tabelle, create-table, partition key, sort key, hash, range, gsi, global secondary index, projection, on-demand, pay_per_request, attribute definitions, key schema, Tabelle erstellen (Schlüssel und Index) |
| [Transaktion](dynamodb/transaktion.md) | dynamodb, transaktion, transaction, transact-write-items, TransactWriteItems, alles oder nichts, acid, atomar, TransactionCanceledException, ConditionalCheckFailed, client request token, lagerbestand, Zwei Änderungen: alles oder nichts (Transaktion) |
| [Zähler](dynamodb/zaehler.md) | dynamodb, zähler, counter, atomic counter, update expression, add, set, if_not_exists, hochzählen, inkrementieren, besucherzähler, update-item, return-values, UPDATED_NEW, Zahl hochzählen (Zähler) |
| [Zurücksetzen (PITR)](dynamodb/zuruecksetzen-pitr.md) | dynamodb, pitr, point-in-time recovery, continuous backups, backup, restore, wiederherstellen, update-continuous-backups, restore-table-to-point-in-time, recovery period, latest restorable time, neue tabelle, Tabelle auf eine frühere Uhrzeit zurücksetzen (PITR) |
| [Zwei Regionen](dynamodb/zwei-regionen.md) | dynamodb, global table, globale tabelle, replica, zweite region, multi-region, replikation, disaster recovery, replica-updates, AWSServiceRoleForDynamoDBReplication, last writer wins, Tabelle in zwei Regionen (Global Table) |

## [Step Functions](step-functions/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Entscheidung](step-functions/aufgaben/entscheidung.md) | step functions, state machine, zustandsautomat, workflow, choice, task, lambda invoke, pass, succeed, fail, asl, jsonpath, bestellung prüfen, Ablauf mit Entscheidung |
| Üben: [Nochmals versuchen](step-functions/aufgaben/nochmals-versuchen.md) | retry, catch, wiederholen, fehlerbehandlung, states.all, backoffrate, maxattempts, intervalseconds, sns publish, benachrichtigung bei fehler, Schritt, Bei Fehler nochmals versuchen |
| [Step Functions einfach erklärt](step-functions/einfach-erklaert.md) | step functions, einfach erklärt, überblick, state machine, ablauf, workflow, mehrere schritte, orchestrierung, standard oder express, serverless, unbekannte aufgabe |
| [Ablauf bauen](step-functions/ablauf-bauen.md) | step functions, jsonpath, choice, resultpath, resultselector, outputpath, payload, catch, catcher, fallback state, States.ALL, nutzlast, entwerfen, workflow studio, daten verloren, Ablauf zusammenklicken (Weiche Funktionen Fehler) |
| [Ablauf erstellen](step-functions/ablauf-erstellen.md) | step functions, state machine, zustandsautomat, workflow, asl, amazon states language, pass, succeed, start-execution, create-state-machine, workflow studio, standard, querylanguage, jsonata, erste schritte, Ersten Ablauf erstellen (State Machine) |
| [API Start](step-functions/api-start.md) | step functions, api gateway, http api, rest api, startexecution, StepFunctions-StartExecution, StartSyncExecution, first-class integration, post, curl, states:StartExecution, apigateway.amazonaws.com, Machine, Lambda, Ablauf über eine Webadresse starten (API) |
| [Automatisch starten](step-functions/automatisch-starten.md) | step functions, eventbridge, regel, rule, scheduler, zeitplan, cron, automatisch starten, states:StartExecution, trigger, events.amazonaws.com, scheduler.amazonaws.com, Machine, Ablauf automatisch starten (Ereignis Zeitplan) |
| [Container starten](step-functions/container-starten.md) | step functions, ecs runtask, runTask.sync, fargate, container job, batch, iam:PassRole, StepFunctionsGetEventsForECSTaskRule, events:PutRule, ecs:RunTask, auf task warten, ECS-Task, Container starten und auf das Ende warten |
| [DynamoDB schreiben](step-functions/dynamodb-schreiben.md) | step functions, dynamodb putitem, getitem, updateitem, arn:aws:states:::dynamodb:putItem, ohne lambda, ConditionalCheckFailedException, dynamodb:PutItem, attribute_not_exists, eintrag speichern, In eine Tabelle schreiben ohne Lambda |
| [Entscheidung (Choice)](step-functions/entscheidung-choice.md) | step functions, choice, verzweigung, bedingung, condition, if else, entscheidung, default, exists, und, oder, jsonata, States.NoChoiceMatched, fail, Verzweigen, Wenn dann: Weg wählen (Choice) |
| [Express](step-functions/express.md) | step functions, express, standard oder express, logging, cloudwatch logs, start-sync-execution, vendedlogs, logging-configuration, log level all error fatal, logs:CreateLogDelivery, not authorized to access the Log Destination, Express-Workflow, Kurzer günstiger Ablauf (Express) |
| [Freigabe abwarten](step-functions/freigabe-abwarten.md) | step functions, task token, waitForTaskToken, callback, freigabe, bestätigung, approval, send-task-success, send-task-failure, SendTaskSuccess, States.Timeout, mensch entscheidet, Auf, Warten bis jemand Ja sagt (Task Token) |
| [Gleichzeitig (Parallel)](step-functions/gleichzeitig-parallel.md) | step functions, parallel, branches, gleichzeitig, zweige, zusammenführen, merge, catch, States.ALL, asl, Mehrere Schritte gleichzeitig (Parallel) |
| [Hilfe: Ablauf](step-functions/hilfe-ablauf.md) | step functions, fehlersuche, failed, execution failed, States.TaskFailed, States.Runtime, States.Timeout, States.Permissions, AccessDeniedException, get-execution-history, redrive, ausführung fehlgeschlagen, hängt, running, Hilfe: Ablauf ist fehlgeschlagen |
| [Lambda aufrufen](step-functions/lambda-aufrufen.md) | step functions, lambda invoke, task, payload, arn:aws:states:::lambda:invoke, retry, lambda:InvokeFunction, States.TaskFailed, AccessDeniedException, funktion aufrufen, Funktion im Ablauf aufrufen (Lambda) |
| [Liste (Map)](step-functions/liste-map.md) | step functions, map, inline map, liste, array, schleife, for each, items, itemprocessor, itemselector, maxconcurrency, iteration, Jeden Eintrag einer Liste verarbeiten (Map) |
| [Nachricht senden](step-functions/nachricht-senden.md) | step functions, sns publish, sqs sendmessage, arn:aws:states:::sns:publish, arn:aws:states:::sqs:sendMessage, ohne lambda, direkte integration, sns:Publish, sqs:SendMessage, mail senden, Nachricht schicken ohne Lambda (SNS SQS) |
| [Warten](step-functions/warten.md) | step functions, wait, warten, pause, seconds, timestamp, zeitpunkt, verzögerung, delay, utc, iso 8601, Sekunden, Im Ablauf warten (Wait) |
| [Werte weitergeben](step-functions/werte-weitergeben.md) | step functions, jsonata, variablen, assign, output, arguments, $states.input, $states.result, $states.context, daten weitergeben, umformen, jsonpath, querylanguage, States.QueryEvaluationError, Schritten, Werte an den nächsten Schritt geben (Variablen) |

## [EventBridge und Scheduler](eventbridge/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Funktion Zeitplan](eventbridge/aufgaben/funktion-zeitplan.md) | eventbridge scheduler, zeitplan, schedule, einmalig, at, cron, rate, zeitzone, europe/zurich, scheduler.amazonaws.com, flexible time window, Funktion zu einer festen Zeit starten |
| Üben: [Server Mail](eventbridge/aufgaben/server-mail.md) | event pattern, ereignismuster, ec2 instance state-change notification, stopped, terminated, sns, regel, rule, benachrichtigung, EC2-Instanz, Mail wenn ein Server stoppt |
| [EventBridge einfach erklärt](eventbridge/einfach-erklaert.md) | eventbridge, einfach erklärt, überblick, ereignis, event, regel, zeitplan, scheduler, automatisch reagieren, serverless, unbekannte aufgabe |
| [Anderes Konto](eventbridge/anderes-konto.md) | eventbridge, cross account, cross region, anderes konto, andere region, event bus policy, put-permission, events:PutEvents, zentraler bus, AccessDeniedException, Ereignisse an anderes Konto oder Region schicken |
| [Archiv](eventbridge/archiv.md) | eventbridge, archive, archiv, replay, nochmals abspielen, wiederholen, start-replay, create-archive, replay-name, retention, events verloren, Ereignisse aufheben und nochmals abspielen |
| [Eigene Ereignisse](eventbridge/eigene-ereignisse.md) | eventbridge, event bus, custom event bus, eigener bus, put-events, event senden, source, detail-type, detail, regel auf bus, event-bus-name, FailedEntryCount, custom event, Eigenen, Eigene Ereignisse senden (Event Bus) |
| [Einmal starten](eventbridge/einmal-starten.md) | eventbridge scheduler, einmalig, one-time schedule, at, zeitzone, europe/zurich, action-after-completion, delete, erinnerung, sommerzeit, scheduler.amazonaws.com, Etwas einmal zu einer bestimmten Zeit starten |
| [Ereignisse loggen](eventbridge/ereignisse-loggen.md) | eventbridge, cloudwatch logs, log group, events mitschreiben, debug, put-resource-policy, resource policy, /aws/events, ec2 state change, events ansehen, Regel, Ereignisse ansehen (in Logs schreiben) |
| [Fehler Queue](eventbridge/fehler-queue.md) | eventbridge, dlq, dead letter queue, retry, wiederholen, maximumretryattempts, maximumeventageinseconds, NO_PERMISSIONS, verlorene events, failedinvocations, zustellung fehlgeschlagen, Regel, Dead-Letter-Queue, Nicht zugestellte Ereignisse aufheben (DLQ) |
| [Filter Beispiele](eventbridge/filter-beispiele.md) | eventbridge, event pattern, filter, prefix, suffix, anything-but, numeric, exists, wildcard, equals-ignore-case, cidr, or, oder, und, test-event-pattern, InvalidEventPatternException, Filter zum Abschreiben (Event Pattern) |
| [Hilfe: Regel](eventbridge/hilfe-regel.md) | eventbridge, fehlersuche, regel löst nicht aus, rule not triggered, failedinvocations, matchedevents, triggeredrules, target wird nicht aufgerufen, event kommt nicht an, disabled, test-event-pattern, Hilfe: Regel startet nicht |
| [Lesbare Mail](eventbridge/lesbare-mail.md) | eventbridge, input transformer, inputpathsmap, inputtemplate, lesbare mail, nachricht umformen, text statt json, put-targets, sns, Lesbare Mail statt JSON (Input Transformer) |
| [Pipe](eventbridge/pipe.md) | eventbridge pipes, pipe, sqs, step functions, fire_and_forget, create-pipe, pipes.amazonaws.com, queue startet workflow, ohne lambda, filter, Nachricht aus Queue startet einen Ablauf (Pipe) |
| [Regel erstellen](eventbridge/regel-erstellen.md) | eventbridge, regel, rule, event pattern, ereignismuster, s3 object created, aws.s3, detail-type, put-rule, put-targets, test-event-pattern, queue policy, eventbridge auf bucket aktivieren, EventBridge-Regel, Beispiel, S3-Upload, Auf ein Ereignis reagieren (Regel) |
| [S3 Mail](eventbridge/s3-mail.md) | eventbridge, s3, object created, object deleted, upload, löschen, hochladen, event notification, eventbridgeconfiguration, mail, sns, prefix, suffix, dateigrösse, Mail wenn eine Datei kommt oder gelöscht wird |
| [Server Zeitplan](eventbridge/server-zeitplan.md) | eventbridge scheduler, ec2 stoppen, ec2 starten, stopinstances, startinstances, kosten sparen, feierabend, cron, universal target, aws-sdk:ec2:stopInstances, automatisch ausschalten, Lambda, Server abends aus morgens ein |
| [Webhook](eventbridge/webhook.md) | eventbridge, api destination, webhook, http endpunkt, connection, api key, x-api-key, events:InvokeApiDestination, externer dienst, post, slack, https aufrufen, Fremde Webadresse aufrufen (Webhook) |
| [Zeitplan](eventbridge/zeitplan.md) | eventbridge, zeitplan, schedule, cron, rate, scheduled rule, eventbridge scheduler, put-rule, put-targets, create-schedule, täglich, alle 5 minuten, utc, zeitzone, Etwas regelmässig starten (Zeitplan) |

## [SQS](sqs/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Feste Reihenfolge](sqs/aufgaben/feste-reihenfolge.md) | fifo queue, .fifo, reihenfolge, message group id, deduplication id, content based deduplication, genau einmal, doppelte nachricht, Nachrichten, Feste Reihenfolge ohne Doppelte |
| [SQS einfach erklärt](sqs/einfach-erklaert.md) | sqs, queue, warteschlange, einfach erklärt, überblick, entkoppeln, decouple, puffer, standard oder fifo, sqs oder sns, unbekannte aufgabe |
| [Anderes Konto](sqs/anderes-konto.md) | sqs, cross-account, anderes konto, queue policy, principal, AccessDenied, sqs:SendMessage, get-queue-url, queue-owner-aws-account-id, Anderes Konto darf die Queue benutzen |
| [Attribute](sqs/attribute.md) | sqs, message attributes, metadaten, DataType, StringValue, message-attribute-names, messageAttributes, stringValue, attribut fehlt, Zusatzinfos mitschicken (Attributes) |
| [Batch](sqs/batch.md) | sqs, batch, send-message-batch, delete-message-batch, SendMessageBatch, 10 nachrichten, durchsatz, weniger aufrufe, BatchRequestTooLong, TooManyEntriesInBatchRequest, Bis, Mehrere Nachrichten auf einmal (Batch) |
| [Fehler Queue](sqs/fehler-queue.md) | sqs, queue, standard queue, dead-letter queue, dlq, redrive policy, maxReceiveCount, deadLetterTargetArn, redrive, kaputte nachricht, retention, Standard-Queue, Kaputte Nachrichten aufheben (Dead-Letter Queue) |
| [FIFO Queue](sqs/fifo-queue.md) | sqs, fifo, .fifo, reihenfolge, duplikate, message group id, deduplication id, content-based deduplication, exactly-once, MissingParameter, FIFO-Queue, Queue mit fester Reihenfolge (FIFO) |
| [Hilfe: Queue](sqs/hilfe-queue.md) | sqs, fehlersuche, nachricht weg, nachricht verschwindet, doppelt, leere antwort, in flight, retention, duplikat, receive count, queue leer, AccessDenied, Hilfe: Nachrichten fehlen oder kommen doppelt |
| [Long Polling](sqs/long-polling.md) | sqs, long polling, short polling, ReceiveMessageWaitTimeSeconds, WaitTimeSeconds, receive message wait time, leere antworten, NumberOfEmptyReceives, kosten senken, Auf Nachrichten warten statt dauernd fragen (Long Polling) |
| [Nachrichten senden](sqs/nachrichten-senden.md) | sqs, send-message, receive-message, delete-message, receipt handle, visibility timeout, long polling, wait time, purge, nachricht löschen, queue leeren, change-message-visibility, Nachrichten senden abholen löschen |
| [Python Abholer](sqs/python-abholer.md) | sqs, ec2, worker, python, boto3, systemd, user data, consumer, instance profile, long polling, Unable to locate credentials, Python-Worker, Server arbeitet eine Queue ab (Python) |
| [Queue Alarm](sqs/queue-alarm.md) | sqs, cloudwatch alarm, queue länge, backlog, ApproximateNumberOfMessagesVisible, ApproximateAgeOfOldestMessage, dlq alarm, QueueName, INSUFFICIENT_DATA, Alarm wenn die Queue voll wird |
| [Redrive](sqs/redrive.md) | sqs, dlq, redrive, start dlq redrive, start-message-move-task, list-message-move-tasks, zurückschieben, dead-letter queue leeren, StartMessageMoveTask, Kaputte Nachrichten nochmals versuchen (Redrive) |
| [SNS & S3](sqs/sns-s3.md) | sqs, queue policy, access policy, sqs:SendMessage, aws:SourceArn, aws:SourceAccount, s3 event notification, sns subscription, Unable to validate the following destination configurations, SNS und S3 dürfen in die Queue schreiben |
| [Verschlüsseln](sqs/verschluesseln.md) | sqs, verschlüsselung, encryption, sse-sqs, sse-kms, kms key, KmsMasterKeyId, SqsManagedSseEnabled, KMS.AccessDeniedException, kms:GenerateDataKey, kms:Decrypt, alias/aws/sqs, Queue verschlüsseln |
| [Verzögern](sqs/verzoegern.md) | sqs, delay queue, message timer, DelaySeconds, delivery delay, verzögert, später zustellen, 15 minuten, ApproximateNumberOfMessagesDelayed, Nachrichten später zustellen (Delay) |
| [Visibility Timeout](sqs/visibility-timeout.md) | sqs, visibility timeout, doppelt verarbeitet, change-message-visibility, in flight, VisibilityTimeout, lambda timeout sechsfach, nachricht verlängern, freigeben, Nachricht wird doppelt verarbeitet (Visibility Timeout) |

## [SNS](sns/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Nachrichten verteilen](sns/aufgaben/nachrichten-verteilen.md) | filter policy, filterrichtlinie, message attributes, messagebody, abonnement, sqs, fanout, bestellung, retoure, Empfänger, Jeder bekommt nur seine Nachrichten |
| [SNS einfach erklärt](sns/einfach-erklaert.md) | sns, topic, verteiler, einfach erklärt, überblick, benachrichtigung, publish subscribe, pub/sub, fan-out, mail, sms, sns oder sqs, unbekannte aufgabe |
| [Anderes Konto](sns/anderes-konto.md) | sns, sqs, cross-account, anderes konto, sns:Subscribe, topic policy, PendingConfirmation, AuthorizationError, abo fremdes konto, Queue in anderem Konto bekommt Nachrichten |
| [Fehler Queue](sns/fehler-queue.md) | sns, dlq, dead-letter queue, abo, redrive policy, RedrivePolicy, deadLetterTargetArn, zustellung fehlgeschlagen, NumberOfNotificationsFailed, SNS-Abo, Nicht zugestellte Nachrichten aufheben (DLQ) |
| [FIFO Topic](sns/fifo-topic.md) | sns, sqs, fifo topic, .fifo, reihenfolge, message group id, deduplication, FifoTopic, ContentBasedDeduplication, InvalidParameter, FIFO-Topic, FIFO-Queue, Nachrichten in fester Reihenfolge (FIFO) |
| [Hilfe: Nachricht](sns/hilfe-nachricht.md) | sns, fehlersuche, mail kommt nicht, PendingConfirmation, alarm ohne mail, NumberOfNotificationsFailed, NumberOfNotificationsFilteredOut, queue leer, lambda startet nicht, kms, AuthorizationError, Hilfe: Mail oder Nachricht kommt nicht an |
| [Lambda Auslöser](sns/lambda-ausloeser.md) | sns, lambda, trigger, abo, subscription, protocol lambda, add-permission, lambda:InvokeFunction, sns.amazonaws.com, resource policy, SNS-Nachricht, Nachricht startet eine Funktion (Lambda) |
| [Mail senden](sns/mail-senden.md) | sns, topic, subscription, abo, e-mail, email, benachrichtigung, publish, pending confirmation, bestätigen, alarm benachrichtigung, notification, SNS-Topic, E-Mail-Abo, Mail verschicken (Topic mit E-Mail) |
| [Mail & SMS](sns/mail-sms.md) | sns, message-structure json, message structure, default, sms kurz, email lang, sqs json, verschiedene texte, InvalidParameter, No default entry in JSON message body, Pro, Protokoll, Mail und SMS mit anderem Text |
| [Nachrichten filtern](sns/nachrichten-filtern.md) | sns, filter policy, FilterPolicy, FilterPolicyScope, MessageBody, MessageAttributes, nachricht filtern, numeric, NumberOfNotificationsFilteredOut, Abo, Nur passende Nachrichten bekommen (Filter) |
| [Raw Message](sns/raw-message.md) | sns, raw message delivery, RawMessageDelivery, json hülle, envelope, Message feld, sqs body, KeyError, message attributes, Nur den reinen Text zustellen (Raw Message) |
| [SMS senden](sns/sms-senden.md) | sns, sms, sandbox, telefonnummer, otp, verify phone number, E.164, transactional, promotional, spend limit, create-sms-sandbox-phone-number, SMS schicken |
| [Topic Policy](sns/topic-policy.md) | sns, topic policy, access policy, sns:Publish, cloudwatch.amazonaws.com, events.amazonaws.com, s3.amazonaws.com, aws:SourceAccount, set-topic-attributes, AuthorizationError, EventBridge, AWS-Dienste dürfen Nachrichten schicken (Topic Policy) |
| [Verschlüsseln](sns/verschluesseln.md) | sns, kms, verschlüsselung, encryption, sse, KmsMasterKeyId, alias/aws/sns, KMSAccessDeniedException, kms:GenerateDataKey, alarm kommt nicht an, SNS-Topic, Nachrichten verschlüsseln (KMS) |
| [Webadresse](sns/webadresse.md) | sns, https, webhook, endpoint, SubscriptionConfirmation, SubscribeURL, PendingConfirmation, confirm-subscription, function url, x-amz-sns-message-type, HTTPS-Endpunkt, SNS-Topic, Nachricht an eine Webadresse schicken (HTTPS) |
| [Zustellung prüfen](sns/zustellung-pruefen.md) | sns, delivery status logging, zustellung protokollieren, SQSSuccessFeedbackRoleArn, SQSFailureFeedbackRoleArn, SuccessFeedbackSampleRate, log group sns, providerResponse, SNS-Zustellungen, Logs, Nachsehen ob die Nachricht ankam |
| [Zwei Queues](sns/zwei-queues.md) | sns, sqs, fan-out, fanout, topic an queue, subscription sqs, queue policy, sqs:SendMessage, aws:SourceArn, raw message delivery, zwei queues, publish, SQS-Queues, Eine Nachricht an zwei Queues (Fan-out) |

## [IAM](iam/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [AccessDenied](iam/aufgaben/accessdenied.md) | accessdenied, not authorized to perform, fehlersuche, explicit deny, implicit deny, bucket arn, objekt arn, least privilege, simulator, passrole, «AccessDenied» beheben |
| [IAM einfach erklärt](iam/einfach-erklaert.md) | iam, einfach erklärt, überblick, benutzer, gruppe, rolle, policy, welche rechte, unbekannte aufgabe |
| [Access Key](iam/access-key.md) | access key, zugriffsschlüssel, rotieren, rotation, wechseln, deaktivieren, LimitExceeded, last used, schlüssel geleakt, create-access-key, update-access-key, delete-access-key, Access Key austauschen |
| [Anderes Konto](iam/anderes-konto.md) | cross account, anderes konto, trust policy, external id, sts:ExternalId, fremdes konto, partner, assume role, bucket in anderem konto, Cross-Account, Zugriff für ein anderes AWS-Konto (Rolle) |
| [Anmelde Bericht](iam/anmelde-bericht.md) | credential report, audit, letzte nutzung, last accessed, unbenutzte benutzer, mfa fehlt, alter schlüssel, password_last_used, access_key_1_last_used_date, get-service-last-accessed-details, zu viele rechte, Wer hat sich wann angemeldet? (Credential Report) |
| [Benutzer & Gruppe](iam/benutzer-gruppe.md) | iam user, benutzer, gruppe, user group, add-user-to-group, attach-group-policy, konsolenzugang, login profile, passwort, readonlyaccess, least privilege, IAM-Benutzer, Rechte, Benutzer und Gruppe erstellen |
| [EC2 Rolle](iam/ec2-rolle.md) | iam role, rolle, instance profile, instanzprofil, trust policy, assume role, ec2 rolle, ssm core, amazonssmmanagedinstancecore, associate-iam-instance-profile, unable to locate credentials, service role, Server darf auf AWS zugreifen (Rolle für EC2) |
| [GitHub Zugriff](iam/github-zugriff.md) | oidc, github actions, openid connect, identity provider, AssumeRoleWithWebIdentity, token.actions.githubusercontent.com, ohne access key, id-token write, sub claim, immutable subject, deployment, OIDC-Rolle, GitHub darf auf AWS zugreifen (OIDC) |
| [MFA](iam/mfa.md) | mfa, multi-factor authentication, zwei-faktor, virtual mfa, authenticator app, totp, enable-mfa-device, create-virtual-mfa-device, aws:multifactorauthpresent, nur mit mfa, security credentials, IAM-Benutzer, Anmeldung mit zweitem Faktor (MFA) |
| [Passwort Regeln](iam/passwort-regeln.md) | password policy, passwort-richtlinie, kennwortrichtlinie, account settings, update-account-password-policy, mindestlänge, passwortablauf, max password age, password reuse, sonderzeichen, IAM-Benutzer, Regeln für Passwörter festlegen |
| [Policy prüfen](iam/policy-pruefen.md) | access analyzer, validate-policy, policy prüfen, findings, SECURITY_WARNING, ERROR, INVALID_ACTION, PASS_ROLE_WITH_STAR_IN_RESOURCE, tippfehler in policy, zu viele rechte, Policy auf Fehler prüfen (Access Analyzer) |
| [Policy schreiben](iam/policy-schreiben.md) | customer managed policy, eigene policy, create-policy, attach-role-policy, attach-group-policy, policy version, json editor, least privilege, resource arn, inline policy, put-role-policy, IAM-Policy, Eigene Rechte schreiben und vergeben (Policy) |
| [Rechte Obergrenze](iam/rechte-obergrenze.md) | permissions boundary, grenze, maximale rechte, delegieren, put-role-permissions-boundary, put-user-permissions-boundary, iam:PermissionsBoundary, implicit deny, no permissions boundary allows, Obergrenze für Rechte setzen (Permissions Boundary) |
| [Rechte testen](iam/rechte-testen.md) | policy simulator, simulate-principal-policy, simulate-custom-policy, allowed, implicitdeny, explicitdeny, rechte testen, berechtigung prüfen, least privilege, context keys, mfa, region, Testen was ein Benutzer darf (Policy Simulator) |
| [Region beschränken](iam/region-beschraenken.md) | aws:RequestedRegion, region sperren, deny, NotAction, nur eu-central-1, us-east-1, explicit deny, globale dienste, region einschränken, Nur eine Region erlauben |
| [Rolle wechseln](iam/rolle-wechseln.md) | assume role, sts, switch role, rolle wechseln, trust policy, temporäre zugangsdaten, profil, source_profile, get-caller-identity, AccessDenied sts:AssumeRole, MaxSessionDuration, In eine andere Rolle wechseln (Assume Role) |
| [Tag Rechte](iam/tag-rechte.md) | abac, tags, aws:PrincipalTag, aws:ResourceTag, attribute based access control, team, nur eigene instanzen, start stop nach tag, dry-run, UnauthorizedOperation, Rechte nach Etikett vergeben (Tags) |

## [Secrets Manager](secrets-manager/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Lambda Passwort](secrets-manager/aufgaben/lambda-passwort.md) | secret, get_secret_value, lambda, umgebungsvariable, passwort nicht im code, getsecretvalue, arn mit zufallszeichen, sechs zeichen, Funktion liest ein Passwort |
| [Secrets Manager einfach erklärt](secrets-manager/einfach-erklaert.md) | secrets manager, kms, einfach erklärt, überblick, passwort speichern, verschlüsseln, welcher dienst, unbekannte aufgabe |
| [Anderes Konto](secrets-manager/anderes-konto.md) | secrets manager, cross-account, resource policy, put-resource-policy, kms key policy, anderes konto, AccessDeniedException, aws/secretsmanager, Anderes Konto darf das Passwort lesen |
| [EC2 Passwort](secrets-manager/ec2-passwort.md) | ec2, secret lesen, instance profile, GetSecretValue, python, boto3, Unable to locate credentials, AccessDeniedException, kein passwort im code, EC2-Instanz, Server liest ein Passwort (EC2) |
| [ECS Passwort](secrets-manager/ecs-passwort.md) | ecs, fargate, secrets, valueFrom, execution role, task definition, umgebungsvariable, ResourceInitializationError, unable to pull secrets, json key, ECS-Task, Container bekommt ein Passwort (ECS) |
| [Hilfe: Passwort](secrets-manager/hilfe-passwort.md) | secrets manager, fehlersuche, AccessDeniedException, ResourceNotFoundException, InvalidRequestException, kms decrypt, timeout, Access to KMS is not allowed, GetSecretValue, Hilfe: Passwort lässt sich nicht lesen |
| [Mehrere Werte](secrets-manager/mehrere-werte.md) | secrets manager, json, key value, mehrere werte, SecretString, einzelner wert, jq, json.loads, get-random-password, zugangsdaten, Werten, Mehrere Werte in einem Secret (JSON) |
| [Mit Vorlage](secrets-manager/mit-vorlage.md) | cloudformation, dynamic reference, resolve:secretsmanager, GenerateSecretString, SecretTargetAttachment, passwort in vorlage, rds, MasterUserPassword, Passwort in einer Vorlage erzeugen (CloudFormation) |
| [Ohne Internet](secrets-manager/ohne-internet.md) | secrets manager, vpc endpoint, interface endpoint, privatelink, private dns, kein internet, timeout, privates subnetz, com.amazonaws.eu-central-1.secretsmanager, endpoint policy, Passwort ohne Internet lesen (VPC Endpoint) |
| [Passwort ändern](secrets-manager/passwort-aendern.md) | secrets manager, version, AWSCURRENT, AWSPREVIOUS, put-secret-value, update-secret-version-stage, rollback, alter wert, zurückrollen, staging label, Passwort ändern und zum alten zurück |
| [Passwort löschen](secrets-manager/passwort-loeschen.md) | secrets manager, delete-secret, restore-secret, recovery window, scheduled for deletion, InvalidRequestException, name schon vergeben, force-delete-without-recovery, cancel deletion, Passwort löschen und zurückholen |
| [Passwort speichern](secrets-manager/passwort-speichern.md) | secrets manager, secret, geheimnis, create-secret, get-secret-value, secretstring, kms key, aws/secretsmanager, passwort speichern, api key, key/value, other type of secret, Passwort speichern und lesen (Secret) |
| [RDS Passwort](secrets-manager/rds-passwort.md) | rds, masterpasswort, master user password, manage master credentials in aws secrets manager, manage-master-user-password, managed rotation, rotation rds, rotate-master-user-password, secret kms key, rds!db, rotationsplan, schedule expression, RDS-Masterpasswort, AWS verwaltet das Datenbank-Passwort |
| [Rotation](secrets-manager/rotation.md) | rotation, secret rotieren, rotation function, lambda rotation, edit rotation, automatic rotation, single user, alternating users, rotate-secret, rotation-lambda-arn, rds secret, schedule expression, rotation fehlgeschlagen, RDS-Secret, Datenbank-Passwort automatisch wechseln (Rotation) |
| [Zweite Region](secrets-manager/zweite-region.md) | secrets manager, replikation, replica, replicate-secret-to-regions, zweite region, disaster recovery, remove-regions-from-replication, stop-replication-to-replica, promote, Passwort in zweite Region kopieren |

## [KMS](kms/README.md)

| Seite | Stichwörter |
|---|---|
| [Key Policy](kms/key-policy.md) | key policy, schlüsselrichtlinie, put-key-policy, get-key-policy, key users, key administrators, kms:decrypt, kms:viaservice, policy view, lockout, root, accessdenied kms, KMS-Keys, Wer darf den Schlüssel benutzen? (Key Policy) |
| [Schlüssel erstellen](kms/schluessel-erstellen.md) | kms, customer managed key, kundenverwalteter schlüssel, cmk, create-key, alias, create-alias, key rotation, schlüsselrotation, enable-key-rotation, symmetric, schedule-key-deletion, KMS-Key, Eigenen Schlüssel zum Verschlüsseln erstellen (KMS) |

## [Systems Manager (SSM)](ssm/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Private Datenbank](ssm/aufgaben/private-datenbank.md) | session manager, port forwarding, portweiterleitung, tunnel, rds, private datenbank, bastion, aws-startportforwardingsessiontoremotehost, session manager plugin, Vom PC auf die private Datenbank |
| [Systems Manager einfach erklärt](ssm/einfach-erklaert.md) | ssm, systems manager, parameter store, einfach erklärt, überblick, server verwalten, welches werkzeug, unbekannte aufgabe |
| [Alle Server](ssm/alle-server.md) | default host management configuration, dhmc, ohne instance profile, fleet manager, update-service-setting, AWSSystemsManagerDefaultEC2InstanceManagementRole, imdsv2, managed instance, Instanzen, Alle Server automatisch verwalten |
| [Automation](ssm/automation.md) | runbook, automation, AWS-RestartEC2Instance, start-automation-execution, AutomationAssumeRole, instanz neu starten, abläufe automatisieren, Fertigen AWS-Ablauf ausführen (Automation) |
| [Eigener Befehl](ssm/eigener-befehl.md) | ssm dokument, command document, schemaVersion 2.2, aws:runShellScript, create-document, send-command, parameter, interpolationType, wiederverwendbares skript, Eigenes, Command-Dokument, Eigenen Befehl als Vorlage speichern (Dokument) |
| [Hilfe: Server](ssm/hilfe-server.md) | managed node, instanz fehlt, TargetNotConnected, connection lost, ssm agent offline, AmazonSSMManagedInstanceCore, ssmmessages, vpc endpoint, ssm-cli get-diagnostics, Fehlersuche, Systems, Manager, Hilfe: Server erscheint nicht in der Liste |
| [Port weiterleiten](ssm/port-weiterleiten.md) | port forwarding, tunnel, AWS-StartPortForwardingSession, localhost, private instanz, rdp, webserver ohne öffentliche ip, start-session, SessionManagerPlugin is not found, Port vom Server auf den eigenen PC holen |
| [Run Command](ssm/run-command.md) | run command, send-command, AWS-RunShellScript, befehl ausführen, mehrere instanzen, tag, get-command-invocation, ausgabe, standardoutput, ssm, ohne ssh, Befehl auf vielen Servern ausführen (Run Command) |
| [Session Manager](ssm/session-manager.md) | session manager, ssm, kein ssh, port 22 zu, start-session, managed node, ssm agent, AmazonSSMManagedInstanceCore, ping status online, vpc endpoint, ssmmessages, ec2messages, Mit, Instanz, Auf den Server ohne SSH (Session Manager) |
| [Sitzung aufzeichnen](ssm/sitzung-aufzeichnen.md) | session logging, sitzung protokollieren, SSM-SessionManagerRunShell, preferences, audit, s3 logging, cloudwatch logging, wer hat was getippt, Session-Manager-Sitzungen, Aufzeichnen was auf dem Server getippt wird |
| [Software Liste](ssm/software-liste.md) | inventory, inventar, AWS-GatherSoftwareInventory, installierte software, version, list-inventory-entries, get-inventory, association, Welche Software ist wo installiert? (Inventory) |
| [State Manager](ssm/state-manager.md) | association, state manager, regelmässig ausführen, zeitplan, create-association, cron, rate, tag target, soll-zustand, AWS-RunShellScript, start-associations-once, Einstellung immer wieder herstellen (State Manager) |
| [Updates](ssm/updates.md) | patch, update, scan, install, AWS-RunPatchBaseline, patch baseline, missing patches, reboot, NoReboot, describe-instance-patch-states, compliance, Instanzen, Updates prüfen und installieren (Patch Manager) |
| [Wartungsfenster](ssm/wartungsfenster.md) | wartungsfenster, maintenance window, zeitplan, patchen nachts, register-task, register-target, cutoff, duration, zeitzone, service role, Wartung zu festen Zeiten (Maintenance Window) |
| [Werte benutzen](ssm/werte-benutzen.md) | resolve:ssm, ssm-secure, dynamic reference, AWS::SSM::Parameter::Value, ecs secrets, valueFrom, umgebungsvariable, execution role, ResourceInitializationError, Gespeicherte Werte in Vorlage und Container benutzen |

## [SSM Parameter Store](parameter-store/README.md)

| Seite | Stichwörter |
|---|---|
| [Mehrere Werte](parameter-store/mehrere-werte.md) | parameter hierarchie, pfad, path, get-parameters-by-path, recursive, get-parameters, get-parameter-history, version, label, label-parameter-version, getparametersbypath accessdenied, Versionen, Verlauf, Mehrere gespeicherte Werte lesen (Pfad) |
| [Wert speichern](parameter-store/wert-speichern.md) | parameter store, ssm parameter, put-parameter, get-parameter, securestring, string, stringlist, with-decryption, aws/ssm, kms key-id, konfiguration speichern, systems manager, Wert speichern und lesen (Parameter Store) |

## [CloudWatch](cloudwatch/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Fehler Mail](cloudwatch/aufgaben/fehler-mail.md) | alarm, lambda errors, fehler, sns, mail, metrik, summe, treat missing data, fehlende daten, insufficient data, überwachung, Lambda-Funktion, Mail wenn eine Funktion Fehler hat |
| [CloudWatch einfach erklärt](cloudwatch/einfach-erklaert.md) | cloudwatch, einfach erklärt, überblick, welcher alarm, monitoring, unbekannte aufgabe |
| [Agent](cloudwatch/agent.md) | cloudwatch agent, amazon-cloudwatch-agent, ec2, arbeitsspeicher, ram, memory, mem_used_percent, disk_used_percent, logdatei an cloudwatch, CWAgent, CloudWatchAgentServerPolicy, fetch-config, amazon linux 2023, Logdateien, Speicher und Disk eines Servers messen (Agent) |
| [Alarm Mail](cloudwatch/alarm-mail.md) | cloudwatch, alarm, put-metric-alarm, sns, benachrichtigung, threshold, schwellwert, statistic, sum, average, period, evaluation periods, cpu alarm, lambda errors, treat missing data, set-alarm-state, CloudWatch-Alarm, SNS-Benachrichtigung, Mail bei zu hohem Wert (Alarm) |
| [Dashboard](cloudwatch/dashboard.md) | cloudwatch, dashboard, widget, put-dashboard, dashboard body, metrik widget, text widget, alarm widget, line graph, number, übersicht, get-dashboard, CloudWatch-Dashboard, Alle Werte auf einer Seite (Dashboard) |
| [Eigene Metrik](cloudwatch/eigene-metrik.md) | cloudwatch, eigene metrik, custom metric, put-metric-data, namespace, dimension, unit, einheit, list-metrics, get-metric-statistics, boto3 put_metric_data, metriken, Eigene Zahlen messen (Custom Metric) |
| [Fehlerquote](cloudwatch/fehlerquote.md) | metric math, expression, fehlerquote, error rate, prozent, put-metric-alarm, metrics, ReturnData, errors / invocations, Alarm ab einer Fehlerquote in Prozent (Metric Math) |
| [Filter Alarm](cloudwatch/filter-alarm.md) | alarm, metrikfilter, metric filter, summe, sum, period, threshold, schwellenwert, missing data, not breaching, insufficient data, fehlgeschlagene anmeldungen |
| [Filtermuster bauen](cloudwatch/filtermuster-bauen.md) | filtermuster, filter pattern, metrikfilter, metric filter, json, feld, wert, bedingung, und, &&, fehlgeschlagen, anmeldung, errorMessage |
| [Live Tail](cloudwatch/live-tail.md) | live tail, logs tail, follow, aws logs tail, start-live-tail, filter-log-events, echtzeit, mitlesen, fehler suchen, filter pattern, Logs live mitlesen (Live Tail) |
| [Logs durchsuchen](cloudwatch/logs-durchsuchen.md) | cloudwatch, logs insights, abfrage, query, fields, filter, stats, sort, limit, bin, @message, @timestamp, lambda report, fehler zählen, start-query, get-query-results, In Logs suchen (Logs Insights) |
| [Logs exportieren](cloudwatch/logs-exportieren.md) | export task, create-export-task, logs archivieren, s3 export, bucket policy, GetBucketAcl failed, PutObject call on the given bucket failed, millisekunden, Logs nach S3 kopieren |
| [Logs löschen](cloudwatch/logs-loeschen.md) | log group, retention, aufbewahrung, never expire, kms, verschlüsselung, associate-kms-key, put-retention-policy, key policy, logs.eu-central-1.amazonaws.com, Logs nach einer Zeit löschen (Retention) |
| [Logs weiterleiten](cloudwatch/logs-weiterleiten.md) | subscription filter, put-subscription-filter, log verarbeiten, awslogs, base64, gzip, logs.amazonaws.com, add-permission, Could not execute the lambda function, Lambda-Funktion, Neue Log-Zeilen sofort verarbeiten (Subscription Filter) |
| [Metrik Beispiele](cloudwatch/metrik-beispiele.md) | metrikfilter, metric filter, filtermuster, filter pattern, metrikwert, metric value, standardwert, default value, dimension, namespace, json log, summe, zählen, pro shop, beispiele, protokollgruppe, Metriken aus Logs erstellen (viele Beispiele) |
| [Server neustarten](cloudwatch/server-neustarten.md) | reboot, recover, neu starten, status check, StatusCheckFailed_Instance, StatusCheckFailed_System, arn:aws:automate, alarm action, ec2 aktion, selbstheilung, Instanz, Hängenden Server automatisch neu starten |
| [Ungewöhnliche Werte](cloudwatch/ungewoehnliche-werte.md) | anomaly detection, anomalie, band, ANOMALY_DETECTION_BAND, put-anomaly-detector, LessThanLowerOrGreaterThanUpperThreshold, kein fester schwellwert, Alarm bei ungewöhnlichen Werten (Anomaly Detection) |
| [Webseite überwachen](cloudwatch/webseite-ueberwachen.md) | canary, synthetics, webseite überwachen, heartbeat, uptime, SuccessPercent, selenium, create-canary, start-canary, erreichbarkeit, Prüfen ob die Webseite erreichbar ist (Canary) |
| [Wort zählen](cloudwatch/wort-zaehlen.md) | metric filter, metrikfilter, logs, filter pattern, fehler zählen, ERROR, put-metric-filter, metric transformation, default value, alarm auf log, log group, put-log-events, Log-Zeilen, Ein Wort in den Logs zählen (Metric Filter) |
| [Zwei Alarme](cloudwatch/zwei-alarme.md) | composite alarm, zusammengesetzter alarm, alarm rule, AND, OR, NOT, put-composite-alarm, weniger fehlalarme, actions suppressor, Nur melden wenn zwei Alarme zutreffen (Composite Alarm) |

## [CloudTrail](cloudtrail/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Dauerhaft aufzeichnen](cloudtrail/aufgaben/dauerhaft-aufzeichnen.md) | cloudtrail, trail, audit, protokoll, s3, multi-region, alle regionen, log file validation, protokolldateiprüfung, management events, verwaltungsereignisse, Änderungen, Alles im Konto dauerhaft aufzeichnen |
| Üben: [Löscher finden](cloudtrail/aufgaben/loescher-finden.md) | event history, ereignisverlauf, wer hat gelöscht, lookup-events, terminateinstances, deletebucket, username, source ip, 90 tage, untersuchung, Herausfinden, Wer hat das gelöscht? |
| [CloudTrail einfach erklärt](cloudtrail/einfach-erklaert.md) | cloudtrail, einfach erklärt, überblick, audit, protokoll, unbekannte aufgabe |
| [CloudWatch Logs](cloudtrail/cloudwatch-logs.md) | cloudtrail, cloudwatch logs, log group, rolle, CloudTrail_CloudWatchLogs_Role, update-trail, cloud-watch-logs-log-group-arn, InvalidCloudWatchLogsRoleArnException, logs insights, Aufzeichnungen an CloudWatch schicken |
| [Echtheit prüfen](cloudtrail/echtheit-pruefen.md) | log file validation, integrität, digest, validate-logs, sha-256, manipulation, hash value doesn't match, not found, enable-log-file-validation, Prüfen, Trail-Logs, Wurden die Aufzeichnungen verändert? |
| [Eigener Bucket](cloudtrail/eigener-bucket.md) | bucket policy, InsufficientS3BucketPolicyException, aws:SourceArn, bucket-owner-full-control, prefix, s3-key-prefix, bestehender bucket, policy ergänzen, Bestehenden, Vorhandenen Bucket für die Aufzeichnung nehmen |
| [Event History](cloudtrail/event-history.md) | event history, ereignisverlauf, lookup-events, 90 tage, wer hat, username, eventname, resourcename, read only, zeitraum, csv, throttling, Nachsehen wer was gemacht hat (Event History) |
| [Firewall Alarm](cloudtrail/firewall-alarm.md) | security group, AuthorizeSecurityGroupIngress, RevokeSecurityGroupIngress, ModifySecurityGroupRules, CreateSecurityGroup, metric filter, alarm, port geöffnet, Alarm wenn jemand die Firewall ändert (Security Group) |
| [Insights](cloudtrail/insights.md) | insights, anomalie, ApiCallRateInsight, ApiErrorRateInsight, put-insight-selectors, ungewöhnliche aktivität, InsightNotEnabledException, CloudTrail-Insight, Ungewöhnliches melden lassen (Insights) |
| [Lambda & DynamoDB](cloudtrail/lambda-dynamodb.md) | data events, Invoke, PutItem, GetItem, DeleteItem, put-event-selectors, advanced event selectors, AWS::Lambda::Function, AWS::DynamoDB::Table, wer hat aufgerufen, Wer hat Funktion oder Tabelle benutzt? (Data Events) |
| [Logs lesen](cloudtrail/logs-lesen.md) | json.gz, zcat, jq, log datei lesen, Records, AWSLogs, s3 sync, userIdentity, sourceIPAddress, eventName, digest, Trail-Logs, Aufzeichnung herunterladen und lesen (jq) |
| [Logs verschlüsseln](cloudtrail/logs-verschluesseln.md) | sse-kms, kms key, key policy, update-trail, kms-key-id, GenerateDataKey, InsufficientEncryptionPolicyException, logs verschlüsseln, Trail-Logs, Aufzeichnungen verschlüsseln (KMS) |
| [Root Alarm](cloudtrail/root-alarm.md) | root login, root user, ConsoleLogin, metric filter, alarm, sicherheit, userIdentity.type, signin, sns mail, test-metric-filter, Root-Benutzer, Alarm wenn sich Root anmeldet |
| [S3 Zugriffe](cloudtrail/s3-zugriffe.md) | data events, datenereignisse, GetObject, PutObject, DeleteObject, put-event-selectors, advanced event selectors, objektzugriff, resources.ARN, wer hat datei gelöscht, Wer hat welche Datei gelesen? (S3 Data Events) |
| [Sofort reagieren](cloudtrail/sofort-reagieren.md) | AWS API Call via CloudTrail, event pattern, eventbridge regel, detail-type, eventName, sns, input transformer, security group, FailedInvocations, Auf, API-Aufruf, Sofort reagieren wenn jemand etwas macht |
| [SQL Suche](cloudtrail/sql-suche.md) | athena, sql, create external table, partition projection, cloudtrail logs, useridentity, start-query-execution, abfrage, query result location, cloudtrail lake, CloudTrail-Logs, Aufzeichnungen mit SQL durchsuchen (Athena) |
| [Trail erstellen](cloudtrail/trail-erstellen.md) | trail, multi-region trail, create-trail, start-logging, audit, s3 bucket, is-multi-region-trail, include global service events, IsLogging, InsufficientS3BucketPolicyException, Aufzeichnung für alle Regionen (Trail) |
| [Verweigerte Zugriffe](cloudtrail/verweigerte-zugriffe.md) | access denied, AccessDenied, UnauthorizedOperation, errorCode, errorMessage, decode-authorization-message, encoded authorization failure message, fehlende berechtigung, failed authentication, Abgelehnte, Verweigerte Zugriffe finden (AccessDenied) |

## [CloudFormation](cloudformation/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Webserver](cloudformation/aufgaben/webserver.md) | template, vorlage, yaml, stack, ec2, security group, user data, fn::base64, sub, parameter, outputs, ami ssm parameter, Webserver mit einer Vorlage bauen |
| [CloudFormation einfach erklärt](cloudformation/einfach-erklaert.md) | cloudformation, einfach erklärt, überblick, infrastructure as code, vorlage lesen, unbekannte aufgabe |
| [Bedingungen (Conditions)](cloudformation/bedingungen-conditions.md) | conditions, mappings, Fn::If, Fn::FindInMap, Fn::Equals, AWS::NoValue, umgebung, test, prod, parameter, instanztyp, Eine Vorlage für Test und Produktion (Conditions) |
| [Change Set](cloudformation/change-set.md) | change set, änderungssatz, create-change-set, execute-change-set, describe-change-set, stack update, aktualisieren, replacement, use-previous-template, usepreviousvalue, vorschau, update_complete, Änderung zuerst ansehen dann ausführen (Change Set) |
| [Daten behalten](cloudformation/daten-behalten.md) | DeletionPolicy, UpdateReplacePolicy, Retain, Snapshot, RetainExceptOnCreate, termination protection, löschschutz, daten behalten, rds, s3, dynamodb, Daten behalten wenn der Stack gelöscht wird |
| [Drift](cloudformation/drift.md) | drift, drift detection, detect-stack-drift, drifted, in_sync, modified, deleted, view drift results, describe-stack-resource-drifts, von hand geändert, abweichung, stack actions, Stacks, Hat jemand etwas von Hand geändert? (Drift) |
| [Export](cloudformation/export.md) | export, Fn::ImportValue, outputs, cross stack reference, list-exports, list-imports, cannot be deleted as it is in use, netzwerk stack, Stacks, Werte an einen anderen Stack geben (Export) |
| [Hilfe: Stack](cloudformation/hilfe-stack.md) | ROLLBACK_COMPLETE, ROLLBACK_IN_PROGRESS, UPDATE_ROLLBACK_FAILED, CREATE_FAILED, DELETE_FAILED, Resource creation cancelled, continue-update-rollback, disable-rollback, stack failure options, InsufficientCapabilities, Fehlersuche, Hilfe: Stack schlägt fehl (Rollback) |
| [Import](cloudformation/import.md) | resource import, importieren, change set type import, resources-to-import, bestehende ressource, IMPORT_COMPLETE, already exists, DeletionPolicy, Von Hand Erstelltes in einen Stack übernehmen (Import) |
| [Lambda Vorlage](cloudformation/lambda-vorlage.md) | lambda vorlage, AWS::Lambda::Function, AWS::IAM::Role, ZipFile, inline code, CAPABILITY_IAM, InsufficientCapabilitiesException, umgebungsvariable, log group, Lambda-Funktion, Fertige Vorlage: Lambda mit Rolle |
| [Nested Stacks](cloudformation/nested-stacks.md) | nested stack, AWS::CloudFormation::Stack, TemplateURL, package, root stack, CAPABILITY_AUTO_EXPAND, verschachtelt, modul, Grosse Vorlage aufteilen (Nested Stacks) |
| [Netz Vorlage](cloudformation/netz-vorlage.md) | vpc vorlage, template, subnetz, internet gateway, nat gateway, route table, zwei az, Fn::GetAZs, Fn::Cidr, yaml, Fertige Vorlage: Netz mit Subnetzen (VPC) |
| [Parameter & Outputs](cloudformation/parameter-outputs.md) | cloudformation template, parameters, parameter, outputs, export, importvalue, ref, getatt, sub, conditions, if, novalue, allowedvalues, aws::ec2::vpc::id, pseudo parameter, stackname, Vorlage mit Fragen und Ergebnissen (Parameters Outputs) |
| [S3 Vorlage](cloudformation/s3-vorlage.md) | bucket vorlage, AWS::S3::Bucket, AWS::S3::BucketPolicy, https erzwingen, versioning, lifecycle, verschlüsselung, public access block, template, Fertige Vorlage: S3-Bucket |
| [Server abwarten](cloudformation/server-abwarten.md) | cfn-init, cfn-signal, CreationPolicy, ResourceSignal, user data, AWS::CloudFormation::Init, Failed to receive 1 resource signal(s), timeout, webserver, Stack wartet bis der Server läuft (cfn-init) |
| [Stack erstellen](cloudformation/stack-erstellen.md) | cloudformation, cfn, stack, create-stack, template, vorlage, yaml, s3 bucket, upload a template file, deploy, rollback, create_failed, stack events, outputs, Beispiel, S3-Bucket, Vorlage hochladen und Stack erstellen |
| [Stack löschen](cloudformation/stack-loeschen.md) | delete-stack, stack löschen, delete_failed, retain resources, force delete, deletionpolicy, retain, termination protection, bucket nicht leer, aufräumen, teardown, delete_complete, Stack löschen auch wenn er hängt |

# Nicht auf der Dienstliste

## [CodeBuild](codebuild/README.md)

| Seite | Stichwörter |
|---|---|
| [Buildspec](codebuild/buildspec.md) | codebuild, buildspec, buildspec.yml, docker build, docker push, ecr login, pre_build, build, post_build, artifacts, imagedefinitions.json, image tag, phasen, yaml, Docker-Build, ECS, Bauanleitung für ein Docker-Image (buildspec) |
| [Image bauen](codebuild/image-bauen.md) | codebuild, build projekt, create-project, privileged mode, privilegiert, docker, ecr push, service role, s3 quelle, source.zip, start-build, build log, managed image, CodeBuild-Projekt, Docker-Image automatisch bauen (CodeBuild) |

## [CodePipeline](codepipeline/README.md)

| Seite | Stichwörter |
|---|---|
| [Pipeline erstellen](codepipeline/pipeline-erstellen.md) | codepipeline, pipeline, ci/cd, source stage, build stage, deploy stage, s3 quelle, codebuild, ecs deploy, imagedefinitions.json, artefakt, artifact store, versioning, automatisch ausrollen, Code automatisch bauen und veröffentlichen (Pipeline) |
| [Pipeline starten](codepipeline/pipeline-starten.md) | codepipeline, release change, start-pipeline-execution, pipeline fehlgeschlagen, failed, get-pipeline-state, errordetails, stage wiederholen, retry, build log, fehlersuche, troubleshooting, Hand, Pipeline starten und Fehler finden |

## [EKS](eks/README.md)

| Seite | Stichwörter |
|---|---|
| [Anwendung starten](eks/anwendung-starten.md) | eks, kubernetes, kubectl, deployment, service, clusterip, replicas, pod, manifest, yaml, kubectl apply, rollout status, namespace, ecr image, Vertiefung, Grundzüge, Anwendung auf Kubernetes starten |
| [Cluster erstellen](eks/cluster-erstellen.md) | eks, kubernetes, k8s, cluster, node group, managed node group, kubectl, update-kubeconfig, cluster role, node role, AmazonEKSClusterPolicy, AmazonEKSWorkerNodePolicy, access entry, worker nodes, EKS-Cluster, Vertiefung, Grundzüge, Kubernetes starten (EKS Cluster) |
| [Mehr Kopien](eks/mehr-kopien.md) | eks, kubernetes, hpa, horizontal pod autoscaler, autoscaling, pods skalieren, cpu, metrics server, kubectl autoscale, kubectl get hpa, averageutilization, replicas, last erzeugen, Vertiefung, Grundzüge, Mehr Kopien bei hoher CPU (Kubernetes) |
