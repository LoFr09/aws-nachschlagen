[Startseite](../README.md) · [Policys](../Policy/INDEX.md)

# Alle Anleitungen

Mit Ctrl+F nach einem Stichwort suchen. Klick auf den Dienst öffnet seine eigene Seite.

Mit KI-Unterstützung (Claude) erstellt. Die Anleitungen sind nicht Schritt für Schritt in AWS nachgespielt, und Menünamen in der Konsole können abweichen.

Neue eigene Anleitung: `_vorlage.md` kopieren.

## Ganze Beispiele von Anfang bis Ende

| Beispiel | Stichwörter |
|---|---|
| [Bei viel Last: Mail schicken und Server dazunehmen](ablaeufe/bei-viel-last-mail-schicken-und-server-dazunehmen.md) | cloudwatch alarm, cpuutilization, autoscalinggroupname, sns, mail, email, pendingconfirmation, einfache skalierung, simple scaling, plus eine instanz, alarm testen, set-alarm-state, period 300, CPU-Alarm |
| [Eigene Namen nur im internen Netz (Route 53)](ablaeufe/eigene-namen-nur-im-internen-netz-route-53.md) | route 53, private hosted zone, privat gehostete zone, interner name, a record, cname, zweiter name, ttl, dig, nslookup, enablednshostnames, enablednssupport, vpc dns, nxdomain, A-Record |
| [Eigenes Netz mit öffentlichem und privatem Server (VPC)](ablaeufe/eigenes-netz-mit-oeffentlichem-und-privatem-server-vpc.md) | vpc, subnetz, öffentlich, privat, internet gateway, route table, routing-tabelle, ohne nat, private instanz, sg referenz, python http.server, curl intern, isoliert |
| [Einfache Webseite ohne Server (S3)](ablaeufe/einfache-webseite-ohne-server-s3.md) | s3, static website hosting, statische webseite, index.html, error.html, fehlerseite, 404, 403, bucket policy, öffentlich, block public access, acl gesperrt, website endpoint |
| [Funktion speichert Dateien in S3 (Lambda)](ablaeufe/funktion-speichert-dateien-in-s3-lambda.md) | lambda, python, s3, putobject, ausführungsrolle, execution role, least privilege, reports, präfix, block public access, test event, accessdenied, S3-Bucket |
| [Webseite im Container laufen lassen (Fargate)](ablaeufe/webseite-im-container-laufen-lassen-fargate.md) | ecs, fargate, container, webseite, öffentliches image, httpd, task definition, aufgabendefinition, einstiegspunkt, entrypoint, befehl, command, awslogs, protokollgruppe, log group, öffentliche ip, service, ohne load balancer, Container-Webseite |
| [Webserver starten, den alle sehen (EC2)](ablaeufe/webserver-starten-den-alle-sehen-ec2.md) | ec2, webserver, httpd, apache, user data, benutzerdaten, instance-id, statusseite, port 80, kein ssh, port 22 zu, öffentliche ip, amazon linux 2023 |
| [Zwei Server mit Load Balancer, kaputte werden ersetzt](ablaeufe/zwei-server-mit-load-balancer-kaputte-werden-ersetzt.md) | alb, load balancer, auto scaling group, asg, target group, zielgruppe, launch template, startvorlage, zwei az, health check, /health, elb health check, unhealthy, 502, 504, min max desired, Zonen |

## [EC2](ec2/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [SSH geht nicht mehr](ec2/aufgaben/ssh-geht-nicht-mehr.md) | fehlersuche, troubleshooting, ssh, port 22, connection timed out, permission denied, connection refused, instanz gestoppt, security group, meine ip, öffentliche ip, route table, network acl, Defekte |
| [EC2 einfach erklärt](ec2/einfach-erklaert.md) | ec2, ebs, einfach erklärt, überblick, server, instanz, festplatte, welcher weg, unbekannte aufgabe |
| [Feste IP-Adresse für einen Server (Elastic IP)](ec2/feste-ip-adresse-fuer-einen-server-elastic-ip.md) | elastic ip, eip, feste ip, statische ip, allocate-address, associate-address, release-address, öffentliche ip bleibt, kosten, Instanz |
| [Firewall für einen Webserver (Security Group)](ec2/firewall-fuer-einen-webserver-security-group.md) | security group, sg, port 80, port 443, kein ssh, port 22, inbound, eingehend, firewall, source group, alb, webserver |
| [Hilfe: Startskript läuft nicht (User Data)](ec2/hilfe-startskript-laeuft-nicht-user-data.md) | user data, benutzerdaten, startskript, cloud-init, cloud-init-output.log, cloud-init status, skript läuft nicht, get-console-output, system log, dnf fehlgeschlagen, base64, Fehler |
| [Ist der Server gesund? (Status Checks)](ec2/ist-der-server-gesund-status-checks.md) | status check, system status, instance status, StatusCheckFailed_System, auto recovery, recover, ec2:recover, impaired, cloudwatch alarm, selbstheilung, einzelne instanz |
| [Server fragt seine eigenen Daten ab (IMDSv2)](ec2/server-fragt-seine-eigenen-daten-ab-imdsv2.md) | imdsv2, imds, instance metadata, metadaten, token, put, 169.254.169.254, instance-id, http-tokens required, 401 unauthorized, curl, hop limit |
| [Server grösser oder kleiner machen (Instanztyp)](ec2/server-groesser-oder-kleiner-machen-instanztyp.md) | instanztyp ändern, resize, change instance type, vertikal skalieren, t3.micro, t3.small, stop start, modify-instance-attribute, architektur, x86_64, arm64, EC2-Instanz |
| [Server kopieren (eigenes AMI)](ec2/server-kopieren-eigenes-ami.md) | ami, image, golden image, create-image, eigenes abbild, no-reboot, deregister, snapshot, owners self, vorlage, launch template ami, Instanz |
| [Server vor Löschen und Stoppen schützen](ec2/server-vor-loeschen-und-stoppen-schuetzen.md) | termination protection, stop protection, löschschutz, stoppschutz, disableApiTermination, disableApiStop, instanz lässt sich nicht löschen |
| [SSH-Schlüssel erstellen (Key Pair)](ec2/ssh-schluessel-erstellen-key-pair.md) | key pair, schlüsselpaar, ssh key, pem, ppk, rsa, ed25519, create-key-pair, import-key-pair, private key, chmod 400 |
| [Vorlage für neue Server (Launch Template)](ec2/vorlage-fuer-neue-server-launch-template.md) | launch template, startvorlage, version, default version, $latest, user data base64, auto scaling, security group im template, imdsv2, create-launch-template, Webserver |
| [Webserver mit Startskript (User Data)](ec2/webserver-mit-startskript-user-data.md) | ec2, run-instances, user data, benutzerdaten, webserver, apache, httpd, dnf, amazon linux 2023, instance-id, imdsv2, kein key pair, öffentliche ip, startseite |
| [Webserver ohne Internet im privaten Netz](ec2/webserver-ohne-internet-im-privaten-netz.md) | privates subnetz, private subnet, kein internet, ohne nat, ohne öffentliche ip, user data, python, http.server, httpd fehlt, dnf scheitert, curl error 28, timeout, unable to find a match, systemd, get-console-output, systemlog, nur aus der vpc erreichbar |
| [Windows-Server starten und verbinden (RDP)](ec2/windows-server-starten-und-verbinden-rdp.md) | windows server, rdp, remote desktop, port 3389, administrator passwort, get-password-data, key pair rsa, mstsc, remmina, decrypt password, Windows-Instanz |

## [EBS](ebs/README.md)

| Seite | Stichwörter |
|---|---|
| [Festplatte sichern und wiederherstellen (Snapshot)](ebs/festplatte-sichern-und-wiederherstellen-snapshot.md) | ebs, snapshot, backup, sicherung, create-snapshot, wiederherstellen, restore, volume aus snapshot, andere az, delete-snapshot, EBS-Snapshot |
| [Festplatte vergrössern (EBS)](ebs/festplatte-vergroessern-ebs.md) | ebs, volume vergrössern, resize, modify-volume, elastic volumes, growpart, xfs_growfs, resize2fs, partition, optimizing, speicher voll, root volume, EBS-Volume, Dateisystem |
| [Zweite Festplatte an einen Server hängen (EBS)](ebs/zweite-festplatte-an-einen-server-haengen-ebs.md) | ebs, volume, datenträger, attach-volume, mkfs, xfs, mount, fstab, uuid, nofail, lsblk, nvme, /data, gleiche az, EBS-Volume |

## [EC2 Auto Scaling](auto-scaling/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Zu festen Zeiten mehr Server](auto-scaling/aufgaben/zu-festen-zeiten-mehr-server.md) | geplante aktion, scheduled action, scheduled scaling, uhrzeit, büroöffnungszeiten, nachts herunterfahren, cron, zeitzone, kosten sparen, Instanzen |
| [Auto Scaling einfach erklärt](auto-scaling/einfach-erklaert.md) | auto scaling, asg, einfach erklärt, überblick, skalieren, welche skalierung, mehr server, unbekannte aufgabe |
| [Alle Server auf den neuen Stand bringen (Instance Refresh)](auto-scaling/alle-server-auf-den-neuen-stand-bringen-instance-refresh.md) | instance refresh, rolling update, neue version, launch template version, start-instance-refresh, min healthy percentage, instance warmup, skip matching, rollback, instanzen ersetzen, Launch-Template-Version |
| [Bei viel Last gleich mehrere Server dazu (Step Scaling)](auto-scaling/bei-viel-last-gleich-mehrere-server-dazu-step-scaling.md) | step scaling, stufenweise skalieren, scaling policy, cloudwatch alarm, StepScaling, step adjustments, MetricIntervalLowerBound, execute-policy, scale out, scale in, CloudWatch-Alarmen |
| [Einen Server vor dem Löschen schützen](auto-scaling/einen-server-vor-dem-loeschen-schuetzen.md) | scale-in protection, instance protection, standby, enter-standby, exit-standby, wartung, instanz aus gruppe nehmen, set-instance-protection, ProtectedFromScaleIn |
| [Geld sparen mit Spot-Servern](auto-scaling/geld-sparen-mit-spot-servern.md) | mixed instances policy, spot instanzen, on-demand, kosten sparen, OnDemandBaseCapacity, OnDemandPercentageAboveBaseCapacity, price-capacity-optimized, capacity rebalancing, AWSServiceRoleForEC2Spot, Group, Instanztypen |
| [Hilfe: Es starten keine Server](auto-scaling/hilfe-es-starten-keine-server.md) | instanz startet nicht, launch failed, activity history, describe-scaling-activities, StatusMessage, insufficient capacity, security group does not exist, Client.InternalError, You are not authorized to use launch template, suspended processes, Fehlersuche, Instanzen |
| [Kaputte Server automatisch ersetzen (Health Check)](auto-scaling/kaputte-server-automatisch-ersetzen-health-check.md) | health check type, elb health check, health-check-type ELB, grace period, unhealthy instanz ersetzen, webserver abgestürzt, selbstheilung, Group |
| [Mail, wenn ein Server dazukommt oder wegfällt](auto-scaling/mail-wenn-ein-server-dazukommt-oder-wegfaellt.md) | benachrichtigung, notification, sns, mail, EC2_INSTANCE_LAUNCH, EC2_INSTANCE_TERMINATE, EC2_INSTANCE_LAUNCH_ERROR, activity notifications, put-notification-configuration, Group, Instanzen |
| [Mehr Server bei hoher CPU (Target Tracking)](auto-scaling/mehr-server-bei-hoher-cpu-target-tracking.md) | target tracking, scaling policy, skalierungsrichtlinie, cpu, ASGAverageCPUUtilization, zielwert 50, put-scaling-policy, alarmhigh, alarmlow, scale out, scale in, cloudwatch alarm, CPU-Auslastung |
| [Mehr Server bei vielen Anfragen](auto-scaling/mehr-server-bei-vielen-anfragen.md) | ALBRequestCountPerTarget, request count per target, anfragen pro ziel, target tracking, ResourceLabel, load balancer, scaling policy, Skalieren, Instanz |
| [Mehr Server bei voller Queue](auto-scaling/mehr-server-bei-voller-queue.md) | sqs, queue länge, backlog per instance, worker skalieren, ApproximateNumberOfMessagesVisible, GroupInServiceInstances, metric math, customized metric, target tracking, SQS-Queue |
| [Mehrere Server hinter einem Load Balancer](auto-scaling/mehrere-server-hinter-einem-load-balancer.md) | auto scaling group, asg, launch template, alb, target group, min max desired, zwei az, health check type elb, grace period, gruppenmetriken, enable-metrics-collection, selbstheilung |
| [Mehrere Server ohne Load Balancer](auto-scaling/mehrere-server-ohne-load-balancer.md) | auto scaling group, asg, ohne load balancer, worker, selbstheilung, feste anzahl, health check ec2, create-auto-scaling-group, launch template, min max desired |
| [Neue Server mit anderer Vorlage starten](auto-scaling/neue-server-mit-anderer-vorlage-starten.md) | launch template version, $Latest, $Default, neue version, version wechseln, zurück zur alten version, rollback, update-auto-scaling-group, modify-launch-template, Launch-Template-Version |
| [Server erst benutzen, wenn er fertig ist (Lifecycle Hook)](auto-scaling/server-erst-benutzen-wenn-er-fertig-ist-lifecycle-hook.md) | lifecycle hook, EC2_INSTANCE_LAUNCHING, Pending:Wait, complete-lifecycle-action, heartbeat timeout, CONTINUE, ABANDON, user data, put-lifecycle-hook, bootstrap, Instanz, Setup, Betrieb |
| [Server vorbereiten, damit sie schnell starten (Warm Pool)](auto-scaling/server-vorbereiten-damit-sie-schnell-starten-warm-pool.md) | warm pool, vorgewärmte instanzen, Warmed:Stopped, Warmed:Pending:Wait, put-warm-pool, langer start, bootzeit, lifecycle hook, reuse on scale in, hibernated, Hochskalieren |
| [Testen, ob bei Last Server dazukommen](auto-scaling/testen-ob-bei-last-server-dazukommen.md) | lasttest, cpu last, stress, yes, scale out testen, scale in, run command, scaling activities, cpuutilization, detailed monitoring, skaliert nicht, Skalierung, CPU-Last |

## [Elastic Load Balancing](elb/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Zwei Anwendungen, ein Load Balancer](elb/aufgaben/zwei-anwendungen-ein-load-balancer.md) | pfadbasiert, path based routing, listener rule, listener-regel, /api/*, zwei target groups, priorität, fixed response, host header |
| [Load Balancer einfach erklärt](elb/einfach-erklaert.md) | elb, load balancer, alb, nlb, einfach erklärt, überblick, welcher load balancer, unbekannte aufgabe |
| [Alle Anfragen aufschreiben (Access Logs)](elb/alle-anfragen-aufschreiben-access-logs.md) | access logs, zugriffsprotokoll, s3, bucket policy, logdelivery.elasticloadbalancing.amazonaws.com, access_logs.s3.enabled, Access Denied for bucket, ELBAccessLogTestFile, ALB |
| [Besucher bleibt beim gleichen Server (Sticky Sessions)](elb/besucher-bleibt-beim-gleichen-server-sticky-sessions.md) | sticky sessions, session affinity, stickiness, cookie, AWSALB, lb_cookie, app_cookie, login verloren, warenkorb weg, modify-target-group-attributes |
| [Feste Antwort oder Umleitung ohne Server](elb/feste-antwort-oder-umleitung-ohne-server.md) | fixed-response, feste antwort, wartungsseite, 503, redirect, umleitung, 301, 302, pfad sperren, 403, listener rule, ALB |
| [Funktion hinter dem Load Balancer (Lambda)](elb/funktion-hinter-dem-load-balancer-lambda.md) | lambda target group, target-type lambda, alb lambda, add-permission, elasticloadbalancing.amazonaws.com, 502 bad gateway, statusCode, isBase64Encoded, serverless, Lambda-Funktion, Ziel |
| [Hilfe: Load Balancer meldet 502, 503 oder 504](elb/hilfe-load-balancer-meldet-502-503-oder-504.md) | 502 bad gateway, 503 service unavailable, 504 gateway timeout, alb fehler, target health, idle timeout, HTTPCode_ELB_5XX_Count, HTTPCode_Target_5XX_Count, Target.Timeout, Fehlersuche |
| [Hilfe: Server ist unhealthy (Health Check)](elb/hilfe-server-ist-unhealthy-health-check.md) | health check, unhealthy, healthy, target health, describe-target-health, matcher, 403, 502, 503, timeout, reason code, health check path, target.timeout, responsecodemismatch, Group, Ziele |
| [HTTPS am Load Balancer einschalten](elb/https-am-load-balancer-einschalten.md) | https, port 443, acm, zertifikat, certificate, tls, ssl, redirect, umleitung, http auf https, 301, dns validierung, cname, route 53, ssl policy, selbstsigniert, HTTPS-Listener, ACM-Zertifikat |
| [Je nach Domain anderer Server (Host-Regel)](elb/je-nach-domain-anderer-server-host-regel.md) | host-header, host regel, host based routing, subdomain, mehrere domains, ein load balancer, listener rule, create-rule, wildcard, ALB, Anfragen, Hostname |
| [Je nach Pfad anderer Server (Pfad-Regel)](elb/je-nach-pfad-anderer-server-pfad-regel.md) | path-pattern, pfad regel, path based routing, listener rule, create-rule, priority, url rewrite, /api, PriorityInUse, 404, ALB, Anfragen |
| [Load Balancer für alles ausser Webseiten (NLB)](elb/load-balancer-fuer-alles-ausser-webseiten-nlb.md) | network load balancer, nlb, tcp, layer 4, feste ip, elastic ip, cross-zone, client ip, create-load-balancer type network, target group tcp |
| [Load Balancer für Webseiten erstellen (ALB)](elb/load-balancer-fuer-webseiten-erstellen-alb.md) | alb, application load balancer, target group, zielgruppe, listener, port 80, health check, internet-facing, zwei az, register-targets, dns name, lastverteilung, HTTP-Listener |
| [Load Balancer nur fürs interne Netz](elb/load-balancer-nur-fuers-interne-netz.md) | internal load balancer, interner alb, scheme internal, private subnetze, backend, app tier, mehrschichtige architektur, nicht aus dem internet erreichbar, Internen, Application |
| [Mehrere Zertifikate am Load Balancer (SNI)](elb/mehrere-zertifikate-am-load-balancer-sni.md) | sni, mehrere zertifikate, mehrere domains, https, acm, add-listener-certificates, zertifikatswarnung, NET::ERR_CERT_COMMON_NAME_INVALID, server name indication, HTTPS-Listener |
| [Neue Version zuerst für wenige (Blue Green)](elb/neue-version-zuerst-fuer-wenige-blue-green.md) | blue green deployment, canary, weighted target groups, gewichtung, forward config, neue version ausrollen, rollback, modify-listener, AWSALBTG, Blue/Green |
| [Server sanft wegnehmen (Deregistration Delay)](elb/server-sanft-wegnehmen-deregistration-delay.md) | deregistration delay, connection draining, draining, ziel entfernen dauert, deployment langsam, 300 sekunden, deregistration_delay.timeout_seconds, unused |

## [Lambda](lambda/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Funktion kann den Bucket nicht lesen](lambda/aufgaben/funktion-kann-den-bucket-nicht-lesen.md) | troubleshooting, fehlersuche, lambda, s3, listbucket, getobject, accessdenied, umgebungsvariable, bucket_name, timeout, handler, logs, statuscode 500, Defekte, Lambda-Funktion, S3-Dateien |
| Üben: [Kontakte von einer Adresse holen](lambda/aufgaben/kontakte-von-einer-adresse-holen.md) | lambda, python, api, json, 404, text formatieren, übung code schreiben |
| Üben: [Quittung aus einer Bestellung machen](lambda/aufgaben/quittung-aus-einer-bestellung-machen.md) | lambda, python, event, liste, schleife, summe, rabatt, text formatieren, übung code schreiben, ohne api |
| [Lambda einfach erklärt](lambda/einfach-erklaert.md) | lambda, serverless, einfach erklärt, überblick, welcher trigger, welche einstellung, funktion ohne server, unbekannte aufgabe |
| [Code ändern und speichern (Deploy)](lambda/code-aendern-und-speichern-deploy.md) | lambda, code ändern, deploy, update function code, zip, neu hochladen, timeout, memory, handler ändern, function updated, konfiguration, Lambda-Code |
| [Daten von einer Adresse holen (Code zum Kopieren)](lambda/daten-von-einer-adresse-holen-code-zum-kopieren.md) | lambda, python, code schreiben, api abfragen, json, 404, urllib, text formatieren, handler, syntaxerror, unexpected indent, keyerror |
| [Fehlgeschlagene Aufrufe aufheben (DLQ)](lambda/fehlgeschlagene-aufrufe-aufheben-dlq.md) | lambda, destination, on failure, on success, dead-letter queue, dlq, asynchron, invocation-type event, retry, put-function-event-invoke-config, sqs:SendMessage, RetriesExhausted, DestinationDeliveryFailures |
| [Funktion aus einem Container starten](lambda/funktion-aus-einem-container-starten.md) | lambda, container image, docker, ecr, package-type image, ImageUri, dockerfile, public.ecr.aws/lambda/python, provenance, InvalidParameterValueException, image manifest not supported, Lambda-Funktion, Container-Image |
| [Funktion darf ins private Netz (VPC)](lambda/funktion-darf-ins-private-netz-vpc.md) | lambda, vpc, private subnetze, security group, vpc-config, AWSLambdaVPCAccessExecutionRole, eni, rds aus lambda, nat gateway, internetzugriff, vpc endpoint, timeout, Lambda-Funktion |
| [Funktion erstellen (mit Rolle)](lambda/funktion-erstellen-mit-rolle.md) | lambda, funktion erstellen, create function, python, execution role, ausführungsrolle, trust policy, zip, deployment, handler, lambda_function, AWSLambdaBasicExecutionRole, Lambda-Funktion |
| [Funktion im Browser aufrufen (Function URL)](lambda/funktion-im-browser-aufrufen-function-url.md) | lambda, function url, url, https, öffentlich, auth type, NONE, AWS_IAM, InvokeFunctionUrl, cors, curl, 403 forbidden, ohne api gateway |
| [Funktion nach Zeitplan starten](lambda/funktion-nach-zeitplan-starten.md) | lambda, zeitplan, schedule, cron, rate, eventbridge trigger, cloudwatch events, regelmässig, täglich, alle 5 minuten, add trigger |
| [Funktion startet, wenn eine Datei kommt (S3)](lambda/funktion-startet-wenn-eine-datei-kommt-s3.md) | lambda, s3 trigger, s3 event, upload, objectcreated, event notification, bucket notification, add-permission, resource-based policy, prefix, suffix, unquote_plus, S3-Upload, S3-Trigger |
| [Funktion startet, wenn sich eine Tabelle ändert](lambda/funktion-startet-wenn-sich-eine-tabelle-aendert.md) | lambda, dynamodb streams, trigger, event source mapping, AWSLambdaDynamoDBExecutionRole, NEW_AND_OLD_IMAGES, TRIM_HORIZON, LATEST, insert, modify, remove, GetRecords, batchItemFailures, Änderungen, DynamoDB-Tabelle |
| [Funktion testen und Fehler lesen](lambda/funktion-testen-und-fehler-lesen.md) | lambda, test event, testen, invoke, payload, logs, cloudwatch logs, log group, /aws/lambda, fehler finden, logs tail, accessdenied, Test-Event |
| [Funktion verarbeitet Nachrichten aus einer Queue (SQS)](lambda/funktion-verarbeitet-nachrichten-aus-einer-queue-sqs.md) | lambda, sqs trigger, event source mapping, queue, batch size, visibility timeout, AWSLambdaSQSQueueExecutionRole, worker, nachrichten verarbeiten, ReportBatchItemFailures, SQS-Queue, SQS-Trigger |
| [Hilfe: Funktion gibt einen Fehler](lambda/hilfe-funktion-gibt-einen-fehler.md) | lambda, internal server error, Runtime.HandlerNotFound, Runtime.ImportModuleError, handler missing on module, cannot find module, unable to import module, KeyError, os.environ, runtime, laufzeit, handler, Fehlersuche |
| [Laufzeit und Speicher einstellen (Timeout)](lambda/laufzeit-und-speicher-einstellen-timeout.md) | lambda, timeout, memory, speicher, memory-size, task timed out, Runtime.OutOfMemory, signal killed, max memory used, report zeile, langsam, cpu, 128 mb |
| [Python-Paket dazugeben (Layer)](lambda/python-paket-dazugeben-layer.md) | lambda, layer, pip, requests, python paket, bibliothek, abhängigkeit, create-layer, publish-layer-version, no module named, Runtime.ImportModuleError, /opt/python |
| [Version festhalten und umschalten (Alias)](lambda/version-festhalten-und-umschalten-alias.md) | lambda, version, alias, publish-version, create-alias, update-alias, $LATEST, qualifier, weighted alias, routing-config, canary, rollback, traffic aufteilen |
| [Umgebungsvariablen eintragen (Werte neben dem Code)](lambda/werte-ausserhalb-vom-code-speichern-umgebungsvariablen.md) | lambda, umgebungsvariablen, environment variables, env, os.environ, konfiguration, tabellenname, bucketname, update function configuration, variables, Lambda-Funktion |
| [Wie viele gleichzeitig laufen (Concurrency)](lambda/wie-viele-gleichzeitig-laufen-concurrency.md) | lambda, concurrency, reserved concurrency, provisioned concurrency, throttling, TooManyRequestsException, Rate Exceeded, 429, cold start, kaltstart, gleichzeitige aufrufe, UnreservedConcurrentExecution |

## [ECS (Fargate)](ecs/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Passwort sicher in den Container geben](ecs/aufgaben/passwort-sicher-in-den-container-geben.md) | secrets, valuefrom, secrets manager, parameter store, umgebungsvariable, execution role, getsecretvalue, resourceinitializationerror, kein klartext |
| Üben: [Zwei Container hinter einem Load Balancer](ecs/aufgaben/zwei-container-hinter-einem-load-balancer.md) | fargate, service, zwei tasks, desired count 2, alb, target group ip, zwei az, hochverfügbar, whoami, health check 404, Container-Service |
| [ECS einfach erklärt](ecs/einfach-erklaert.md) | ecs, fargate, container, einfach erklärt, überblick, cluster, service, task, task definition, unbekannte aufgabe |
| [Bei Fehler zurück zur alten Version (Circuit Breaker)](ecs/bei-fehler-zurueck-zur-alten-version-circuit-breaker.md) | ecs, deployment circuit breaker, rollback, automatisch zurückrollen, rolloutState, FAILED, ROLLBACK_SUCCESSFUL, deploymentConfiguration, rolling update, kaputtes image, Fehlerhaftes |
| [Container darf auf S3 und anderes zugreifen (Task Role)](ecs/container-darf-auf-s3-und-anderes-zugreifen-task-role.md) | ecs, fargate, task role, taskRoleArn, execution role, AccessDenied, Unable to locate credentials, ecs-tasks.amazonaws.com, s3 aus container, iam:PassRole, AWS-Dienste |
| [Container einmal laufen lassen (Task)](ecs/container-einmal-laufen-lassen-task.md) | ecs, fargate, run-task, standalone task, einmaliger task, job, batch, migration, command override, overrides, exit code, tasks-stopped, Einmaligen |
| [Container günstiger laufen lassen (Spot)](ecs/container-guenstiger-laufen-lassen-spot.md) | ecs, fargate spot, FARGATE_SPOT, capacity provider, capacity provider strategy, base, weight, kosten sparen, SpotInterruption, Your Spot Task was interrupted, stopTimeout, Service |
| [Container mit Load Balancer (Service)](ecs/container-mit-load-balancer-service.md) | ecs, fargate, service, create-service, desired count, application load balancer, alb, target group, target type ip, awsvpc, security group, assign public ip, zwei az, multi az, listener, Tasks |
| [Container nach Zeitplan starten](ecs/container-nach-zeitplan-starten.md) | ecs, geplanter task, scheduled task, cron, eventbridge scheduler, run-task, zeitplan, create-schedule, scheduler.amazonaws.com, iam:PassRole, zeitzone |
| [Container ohne Internet laufen lassen (Endpoints)](ecs/container-ohne-internet-laufen-lassen-endpoints.md) | ecs, fargate, privates subnetz, ohne internet, ohne nat, vpc endpoint, ecr.api, ecr.dkr, logs, s3 gateway endpoint, CannotPullContainerError, ResourceInitializationError, assignPublicIp DISABLED, Fargate-Task |
| [Container rufen sich mit Namen auf (Service Connect)](ecs/container-rufen-sich-mit-namen-auf-service-connect.md) | ecs, service connect, service discovery, namespace, cloud map, clientAliases, portName, dnsName, microservices, interner aufruf, bad address, could not resolve host |
| [Container vorbereiten (Cluster, Task Definition)](ecs/container-vorbereiten-cluster-task-definition.md) | ecs, fargate, cluster, task definition, taskdefinition, execution role, ecsTaskExecutionRole, awslogs, cloudwatch logs, port mapping, containerport, awsvpc, cpu, memory, register-task-definition |
| [Dateien des Containers behalten (EFS)](ecs/dateien-des-containers-behalten-efs.md) | ecs, fargate, efs, volume, mountpoints, efsVolumeConfiguration, mount target, nfs, port 2049, persistente daten, gemeinsamer speicher, ResourceInitializationError, failed to invoke EFS utils, EFS-Volume, Fargate-Task |
| [Hilfe: Container stoppt sofort wieder](ecs/hilfe-container-stoppt-sofort-wieder.md) | ecs, fargate, task stoppt, stopped task, stoppedreason, stopcode, CannotPullContainerError, ResourceInitializationError, essential container exited, exit code, health check, unhealthy, service events, fehlersuche, troubleshooting, Tasks |
| [In einen laufenden Container einsteigen (ECS Exec)](ecs/in-einen-laufenden-container-einsteigen-ecs-exec.md) | ecs exec, execute-command, enable-execute-command, shell im container, ssm, session manager plugin, ssmmessages, task role, debuggen, ExecuteCommandAgent, /bin/sh, Fargate-Container |
| [Mehr Container bei hoher CPU](ecs/mehr-container-bei-hoher-cpu.md) | ecs, service auto scaling, application auto scaling, target tracking, cpu, ECSServiceAverageCPUUtilization, desiredcount, min max, skalieren, register-scalable-target, put-scaling-policy |
| [Neue Version des Containers veröffentlichen](ecs/neue-version-des-containers-veroeffentlichen.md) | ecs, deployment, neues image, update-service, neue revision, task definition revision, rolling update, force-new-deployment, v2, rollout, image tauschen, ausrollen |
| [Prüfen, ob der Container gesund ist (Health Check)](ecs/pruefen-ob-der-container-gesund-ist-health-check.md) | ecs, health check, healthcheck, container health, HEALTHY, UNHEALTHY, UNKNOWN, CMD-SHELL, startPeriod, interval, retries, Task failed container health checks, wget, curl |

## [ECR](ecr/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Image von Docker Hub über AWS holen](ecr/aufgaben/image-von-docker-hub-ueber-aws-holen.md) | pull through cache, docker hub, registry-1.docker.io, ecr-pullthroughcache, access token, secret, batchimportupstreamimage, createrepository, rate limit, traefik whoami, Pull-Through-Cache |
| [ECR einfach erklärt](ecr/einfach-erklaert.md) | ecr, registry, docker, image, einfach erklärt, überblick, repository, tag, push, pull, unbekannte aufgabe |
| [Alte Images automatisch löschen (Lifecycle)](ecr/alte-images-automatisch-loeschen-lifecycle.md) | ecr, lifecycle policy, lebenszyklus, alte images löschen, untagged, expire, imagecountmorethan, sinceimagepushed, rulepriority, aufräumen, cleanup |
| [Anderes Konto darf Images holen](ecr/anderes-konto-darf-images-holen.md) | ecr, repository policy, cross-account, anderes konto, set-repository-policy, pull access denied, 403 forbidden, not authorized to perform ecr:BatchGetImage |
| [Eigenes Image hochladen (Push)](ecr/eigenes-image-hochladen-push.md) | ecr, repository, docker push, image hochladen, tag, scan on push, tag immutability, get-login-password, docker login, registry, dockerfile, build |
| [Ein Image für Intel und ARM](ecr/ein-image-fuer-intel-und-arm.md) | ecr, multi-arch, multi-platform, arm64, amd64, graviton, buildx, manifest list, image index, exec format error, Tag |
| [Fremdes Image nach AWS kopieren](ecr/fremdes-image-nach-aws-kopieren.md) | ecr, image kopieren, docker hub, public ecr, docker tag, docker push, imagetools create, crane, toomanyrequests, rate limit, exec format error, mirror, Registry |
| [Hat das Image Sicherheitslücken? (Scan)](ecr/hat-das-image-sicherheitsluecken-scan.md) | ecr, image scan, scan on push, schwachstellen, vulnerabilities, cve, findings, severity, critical, high, basic scanning, describe-image-scan-findings, Scan-Ergebnis, Images |
| [Hilfe: Image hochladen oder holen geht nicht](ecr/hilfe-image-hochladen-oder-holen-geht-nicht.md) | ecr, no basic auth credentials, 403 forbidden, denied, name unknown, repository does not exist, not found, pull access denied, token expired, timeout, CannotPullContainerError, ImageTagAlreadyExistsException, exec format error, Fehlersuche |
| [Images in eine andere Region kopieren (Replikation)](ecr/images-in-eine-andere-region-kopieren-replikation.md) | ecr, replication, replikation, cross-region, cross-account, andere region, disaster recovery, put-replication-configuration, repositoryFilters, PREFIX_MATCH |
| [Images laufend auf Lücken prüfen (Inspector)](ecr/images-laufend-auf-luecken-pruefen-inspector.md) | ecr, enhanced scanning, inspector, schwachstellen, vulnerability, cve, continuous scan, scan on push, SCAN_ELIGIBILITY_EXPIRED, put-registry-scanning-configuration, Amazon |
| [Images löschen](ecr/images-loeschen.md) | ecr, image löschen, batch-delete-image, untagged, tag entfernen, digest, delete-repository, RepositoryNotEmptyException, speicher aufräumen, Hand |
| [Images mit eigenem Schlüssel verschlüsseln (KMS)](ecr/images-mit-eigenem-schluessel-verschluesseln-kms.md) | ecr, kms, verschlüsselung, encryption at rest, customer managed key, encryptionConfiguration, encryptionType, AES256, alias/aws/ecr, KmsException, Repository, KMS-Key |
| [Images ohne Internet holen (VPC Endpoints)](ecr/images-ohne-internet-holen-vpc-endpoints.md) | ecr, vpc endpoint, privatelink, ecr.api, ecr.dkr, s3 gateway, starport-layer-bucket, endpoint policy, docker pull timeout, private dns, conflicting DNS domain, ohne internet |
| [Immer genau dasselbe Image benutzen (Digest)](ecr/immer-genau-dasselbe-image-benutzen-digest.md) | ecr, digest, sha256, image pinnen, tag kann sich ändern, imageDigest, docker pull digest, task definition, reproduzierbar |
| [Repository entsteht beim Hochladen von selbst](ecr/repository-entsteht-beim-hochladen-von-selbst.md) | ecr, repository creation template, create on push, CREATE_ON_PUSH, repository automatisch anlegen, vorlage, name unknown, repository does not exist, prefix, ROOT |
| [Versionen dürfen nicht überschrieben werden (Tag Immutability)](ecr/versionen-duerfen-nicht-ueberschrieben-werden-tag-immutability.md) | ecr, tag immutability, immutable, mutable, tags überschreiben verhindern, ImageTagAlreadyExistsException, put-image-tag-mutability, IMMUTABLE_WITH_EXCLUSION, latest, Image-Tags |

## [VPC](vpc/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Netz planen nach Anzahl Geräte](vpc/aufgaben/netz-planen-nach-anzahl-geraete.md) | cidr berechnen, subnetting, subnetzmaske, anzahl hosts, nutzbare adressen, 5 reservierte, /26, /25, /24, main route table, haupt-routing-tabelle, network acl, http https |
| [VPC einfach erklärt](vpc/einfach-erklaert.md) | vpc, netzwerk, einfach erklärt, überblick, subnetz, firewall, was nehme ich, vpn, unbekannte aufgabe |
| [Eigenes Netz erstellen (VPC mit Subnetzen)](vpc/eigenes-netz-erstellen-vpc-mit-subnetzen.md) | vpc, eigene vpc, subnet, subnetz, public subnet, private subnet, internet gateway, igw, route table, routing, availability zone, az, dns hostnames, map public ip, 0.0.0.0/0 |
| [Finden, was die Verbindung blockiert (Reachability Analyzer)](vpc/finden-was-die-verbindung-blockiert-reachability-analyzer.md) | vpc, reachability analyzer, network insights, erreichbarkeit, verbindung prüfen, security group blockiert, route fehlt, nacl, eni_sg_rules_mismatch, no_route_to_destination, subnet_acl_restriction, start-network-insights-analysis |
| [Firewall für ein ganzes Subnetz (Network ACL)](vpc/firewall-fuer-ein-ganzes-subnetz-network-acl.md) | network acl, nacl, acl, subnetz firewall, stateless, ephemeral ports, rule number, deny, allow, inbound, outbound, 1024-65535, ip sperren |
| [Ganzes Netz löschen (VPC)](vpc/ganzes-netz-loeschen-vpc.md) | vpc, löschen, aufräumen, delete-vpc, dependencyviolation, has dependencies and cannot be deleted, netzwerkkarte, eni, subnet, route table, internet gateway, skript, cleanup, Reihenfolge |
| [Hilfe: Server ist nicht erreichbar](vpc/hilfe-server-ist-nicht-erreichbar.md) | fehlersuche, troubleshooting, nicht erreichbar, timeout, connection refused, verbindung verweigert, 403, security group, nacl, route table, internet gateway, öffentliche ip, ssm offline, reachability analyzer, Instanz, Prüfreihenfolge |
| [Internet für private Server, günstig (NAT-Instanz)](vpc/internet-fuer-private-server-guenstig-nat-instanz.md) | vpc, nat, nat instance, nat-instanz, nat gateway ersetzen, source destination check, sourcedestcheck, iptables, masquerade, ip_forward, privates subnetz, internet, kosten sparen, modify-instance-attribute, replace-route |
| [Internet für private Server (NAT Gateway)](vpc/internet-fuer-private-server-nat-gateway.md) | nat gateway, nat, private subnet, privates subnetz, elastic ip, eip, route table, 0.0.0.0/0, ausgehend internet, outbound, ssm agent, dnf install, available, Subnetze |
| [IPv6 im Netz einschalten](vpc/ipv6-im-netz-einschalten.md) | vpc, ipv6, dual stack, egress-only internet gateway, eigw, ::/0, /56, /64, ipv6 cidr, privates subnetz ipv6, create-egress-only-internet-gateway, associate-vpc-cidr-block, there are existing ipv6 routes |
| [Liste von IP-Adressen wiederverwenden (Prefix List)](vpc/liste-von-ip-adressen-wiederverwenden-prefix-list.md) | vpc, prefix list, managed prefix list, pl-, ip-liste, security group, cloudfront origin-facing, com.amazonaws.global.cloudfront.origin-facing, max entries, rulespersecuritygrouplimitexceeded, create-managed-prefix-list, Route, Table |
| [Mehrere Netze verbinden (Transit Gateway)](vpc/mehrere-netze-verbinden-transit-gateway.md) | vpc, transit gateway, tgw, attachment, vpc verbinden, hub, route table, propagation, association, tgw-attach, incorrectstate, create-transit-gateway, create-transit-gateway-vpc-attachment, Zwei, VPCs |
| [Namen im Netz einschalten (DNS)](vpc/namen-im-netz-einschalten-dns.md) | vpc, dns, enablednssupport, enablednshostnames, dns hostnames, dns resolution, dhcp, dhcp option set, domain-name, domain-name-servers, amazonprovideddns, resolv.conf, suchdomain, ntp, associate-dhcp-options, DNS-Einstellungen |
| [Netzverkehr aufschreiben (Flow Logs)](vpc/netzverkehr-aufschreiben-flow-logs.md) | flow logs, flow log, vpc flow logs, netzwerk-logs, cloudwatch logs, log group, reject, accept, traffic type, iam rolle, vpc-flow-logs.amazonaws.com, fehlersuche netzwerk |
| [Nur der Webserver darf zur Datenbank (Security Group)](vpc/nur-der-webserver-darf-zur-datenbank-security-group.md) | security group, sg, firewall, inbound rule, eingehend, source security group, sg referenz, sg-chaining, alb sg, web sg, db sg, port 80, port 443, port 3306, port 5432, least privilege, Groups, Web-, Datenbankschicht, Verweis |
| [S3 und AWS-Dienste ohne Internet (VPC Endpoints)](vpc/s3-und-aws-dienste-ohne-internet-vpc-endpoints.md) | vpc endpoint, gateway endpoint, interface endpoint, privatelink, s3 endpoint, ssm, ssmmessages, ec2messages, session manager, private dns, ohne internet, kein nat, endpoint sg, port 443 |
| [Über einen Zwischenserver auf private Server (Bastion)](vpc/ueber-einen-zwischenserver-auf-private-server-bastion.md) | vpc, bastion, bastion host, jump host, sprungserver, ssh, proxyjump, privates subnetz, private instanz, key pair, security group, port 22, permission denied publickey, connection timed out, SSH-Sprung, Subnetze |
| [Zwei Netze verbinden (Peering)](vpc/zwei-netze-verbinden-peering.md) | vpc peering, peering connection, pcx, zwei vpcs verbinden, accept, route table, peer vpc, cidr überlappung, nicht transitiv, security group peer, private ip |

## [Route 53](route53/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Übung 1: Vier einfache Einträge](route53/aufgaben/uebung-1-vier-einfache-eintraege.md) | hosted zone, a record, cname, www, mx, mailserver, priorität, txt, verifizierung, apex, zonenspitze, dig, subdomain, DNS-Einträge |
| Üben: [Übung 2: Bäckerei mit Mail und Telefon](route53/aufgaben/uebung-2-baeckerei-mit-mail-und-telefon.md) | subdomain, a record, ttl, cname, mx, spf, txt, srv, mailserver, telefon, sip, udp, DNS |
| Üben: [Übung 3: Arztpraxis mit Mail beim Anbieter](route53/aufgaben/uebung-3-arztpraxis-mit-mail-beim-anbieter.md) | apex, zonenspitze, mx, mailanbieter, spf include, dkim, _domainkey, dmarc, _dmarc, txt, cname, leerer name, DNS |
| Üben: [Übung 4: Festival mit zwei Servern](route53/aufgaben/uebung-4-festival-mit-zwei-servern.md) | aaaa, ipv6, wildcard, sternchen, zwei ip adressen, caa, zertifikat, acm, keine mail, null spf, subdomain, DNS |
| Üben: [Übung 5: Sieben Fehler finden](route53/aufgaben/uebung-5-sieben-fehler-finden.md) | fehlersuche, cname falsch, mx reihenfolge, spf doppelt, softfail, srv name, ttl, datensatzname, nicht berechtigt, DNS-Fehlersuche, Velokurier |
| [Route 53 einfach erklärt](route53/einfach-erklaert.md) | route53, dns, einfach erklärt, überblick, welcher eintrag, welches routing, hosted zone, unbekannte aufgabe |
| [Alle DNS-Anfragen aufschreiben (Query Logging)](route53/alle-dns-anfragen-aufschreiben-query-logging.md) | route53, query logging, dns log, abfragen protokollieren, cloudwatch logs, us-east-1, resource policy, resolver query logging, vpc dns log, insufficientcloudwatchlogsresourcepolicy, create-query-logging-config, DNS-Abfragen |
| [Bei Ausfall auf Ersatz wechseln (Failover)](route53/bei-ausfall-auf-ersatz-wechseln-failover.md) | route53, health check, failover, failover routing, primary, secondary, active-passive, set identifier, healthcheckid, evaluate target health, dns failover, zweite region, ausfallsicherheit, route53_healthchecks, Failover-Routing, Primary/Secondary |
| [Besucher nach Prozent aufteilen (Weighted)](route53/besucher-nach-prozent-aufteilen-weighted.md) | route53, weighted, weighted routing, gewichtet, gewicht, weight, setidentifier, prozent, canary, blue green, neue version testen, lastverteilung dns, invalidchangebatch, change-resource-record-sets, Verkehr |
| [Besucher zur schnellsten Region schicken (Latency)](route53/besucher-zur-schnellsten-region-schicken-latency.md) | route53, latency, latency routing, latenz, region, schnellste region, multi region, setidentifier, zwei regionen, alb, alias, evaluatetargethealth, invalidchangebatch, Benutzer |
| [DNS-Einträge machen (Webseite, Mail, Telefon)](route53/dns-eintraege-machen-webseite-mail-telefon.md) | route53, dns, a record, cname, mx, txt, spf, srv, datensatzname, datensatz erstellen, subdomain, changeresourcerecordsets, not authorized, nicht berechtigt, mail1, mail2, sip, www |
| [DNS zwischen Firma und AWS verbinden (Resolver)](route53/dns-zwischen-firma-und-aws-verbinden-resolver.md) | route53, resolver, vpc resolver, inbound endpoint, outbound endpoint, forwarding rule, hybrid dns, on-premises, firmennetz, vpn, weiterleitung, port 53, create-resolver-endpoint, create-resolver-rule, Endpoints |
| [Domain auf Load Balancer oder CloudFront zeigen (Alias)](route53/domain-auf-load-balancer-oder-cloudfront-zeigen-alias.md) | route53, alias, alias record, a record alias, alb, load balancer, cloudfront, distribution, zone apex, canonicalhostedzoneid, z2fdtndataqyw2, evaluate target health, cname, dns, Alias-Record |
| [Gekaufte Domain zu AWS bringen (Name Server)](route53/gekaufte-domain-zu-aws-bringen-name-server.md) | route53, registrar, domain extern, name server, nameserver umstellen, ns, zonendatei importieren, zone file, bind, dnssec, ds record, servfail, dns umzug, whois |
| [Hilfe: Name wird nicht gefunden](route53/hilfe-name-wird-nicht-gefunden.md) | route53, fehlersuche, dns, nxdomain, servfail, name or service not known, could not resolve host, falsche ip, alte ip, dig, nslookup, name server, private hosted zone, ttl, cache, DNS-Name |
| [Interne Namen in mehreren Netzen (Private Hosted Zone)](route53/interne-namen-in-mehreren-netzen-private-hosted-zone.md) | route53, private hosted zone, privat gehostete zone, mehrere vpcs, vpc verknüpfen, associate-vpc-with-hosted-zone, anderes konto, cross account, create-vpc-association-authorization, notauthorizedexception, interner name, nxdomain |
| [Je nach Land andere Adresse (Geolocation)](route53/je-nach-land-andere-adresse-geolocation.md) | route53, geolocation, geo routing, land, kontinent, countrycode, continentcode, default record, schweiz, ch, eu, sprache, test-dns-answer, edns0, noerror ohne antwort |
| [Mehrere Adressen, nur gesunde (Multivalue)](route53/mehrere-adressen-nur-gesunde-multivalue.md) | route53, multivalue, multivalue answer, mehrere ips, health check, dns round robin, lastverteilung ohne load balancer, multivalueanswer, setidentifier, acht records |
| [Subdomain jemand anderem geben (Delegieren)](route53/subdomain-jemand-anderem-geben-delegieren.md) | route53, subdomain, delegieren, delegation, ns record, name server, eigene zone, anderes konto, dev.example.com, nxdomain, hosted zone, parent zone |
| [Vor einem Umzug: Wartezeit senken (TTL)](route53/vor-einem-umzug-wartezeit-senken-ttl.md) | route53, ttl, time to live, umzug, migration, dns cache, neue ip, schnell umschalten, alte ip bleibt, 300, 60, 172800, ns ttl |
| [Zone erstellen und Name auf IP zeigen (Hosted Zone)](route53/zone-erstellen-und-name-auf-ip-zeigen-hosted-zone.md) | route53, route 53, hosted zone, public hosted zone, private hosted zone, a record, a-eintrag, dns, record, ttl, change-resource-record-sets, upsert, name server, ns, vpc dns, A-Record |
| [Zone sichern und kopieren](route53/zone-sichern-und-kopieren.md) | route53, export, backup, sichern, zone kopieren, zone migrieren, anderes konto, jq, list-resource-record-sets, change-batch, import, zonendatei, Hosted |

## [CloudFront](cloudfront/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Webseite weltweit und nur mit HTTPS](cloudfront/aufgaben/webseite-weltweit-und-nur-mit-https.md) | cloudfront, s3, https erzwingen, redirect http to https, default root object, index.html, kontaktseite, statische webseite, oac, acm, zertifikat, us-east-1 |
| [CloudFront einfach erklärt](cloudfront/einfach-erklaert.md) | cloudfront, cdn, einfach erklärt, überblick, distribution, origin, behavior, was nehme ich, unbekannte aufgabe |
| [Alle Besuche aufschreiben (Logs nach S3)](cloudfront/alle-besuche-aufschreiben-logs-nach-s3.md) | cloudfront, access logs, standard logging, standard logging v2, zugriffe protokollieren, s3, log delivery, put-delivery-source, put-delivery-destination, create-delivery, delivery.logs.amazonaws.com, us-east-1 |
| [Alte Adresse auf neue umleiten (Function)](cloudfront/alte-adresse-auf-neue-umleiten-function.md) | cloudfront, cloudfront functions, function, redirect, umleitung, 301, 302, www, viewer request, javascript, cloudfront-js-2.0, publish, functionassociations, functioninuse, URLs |
| [Alte Seite wird noch gezeigt: Cache leeren](cloudfront/alte-seite-wird-noch-gezeigt-cache-leeren.md) | cloudfront, invalidation, invalidierung, cache leeren, cache löschen, alte version, neue inhalte, create-invalidation, paths, wildcard, /* |
| [Bei Ausfall Ersatzquelle benutzen (Origin Failover)](cloudfront/bei-ausfall-ersatzquelle-benutzen-origin-failover.md) | cloudfront, origin group, origin failover, zweiter bucket, ausfallsicherheit, primary, secondary, statuscodes, 500, 502, 503, 504, hochverfügbar, zweite region |
| [CloudFront vor einen Load Balancer stellen](cloudfront/cloudfront-vor-einen-load-balancer-stellen.md) | cloudfront, alb, load balancer, custom origin, distribution, prefix list, com.amazonaws.global.cloudfront.origin-facing, custom header, x-origin-verify, direkter zugriff sperren, cachingdisabled, allviewer, 502, 504, Application |
| [CloudFront vor einen privaten S3-Bucket stellen (OAC)](cloudfront/cloudfront-vor-einen-privaten-s3-bucket-stellen-oac.md) | cloudfront, distribution, cdn, oac, origin access control, s3 origin, privat, bucket policy, aws:sourcearn, default root object, index.html, cache policy, redirect-to-https, custom error response |
| [Datei nur mit geheimem Link öffnen (Signed URL)](cloudfront/datei-nur-mit-geheimem-link-oeffnen-signed-url.md) | cloudfront, signed url, signierte url, key group, public key, trusted key group, ablaufzeit, privater download, accessdenied, key-pair-id, aws cloudfront sign, openssl, URLs |
| [Eigene Fehlerseite zeigen (404)](cloudfront/eigene-fehlerseite-zeigen-404.md) | cloudfront, fehlerseite, error page, custom error response, 404, 403, 503, accessdenied, error caching minimum ttl, single page app, index.html, customerrorresponses, Fehlerseiten |
| [Eigenen Namen für CloudFront benutzen](cloudfront/eigenen-namen-fuer-cloudfront-benutzen.md) | cloudfront, eigene domain, custom domain, alternate domain name, cname, alias, acm, zertifikat, us-east-1, sni-only, route 53, alias record, a record, aaaa, Z2FDTNDATAQYW2, https, ACM-Zertifikat, Distribution |
| [Hilfe: CloudFront meldet 403, 502 oder 504](cloudfront/hilfe-cloudfront-meldet-403-502-oder-504.md) | cloudfront, 403, 502, 504, accessdenied, access denied, bad gateway, gateway timeout, the request could not be satisfied, error from cloudfront, oac, signed url, nons3origindnserror, fehlersuche |
| [Länder sperren oder erlauben](cloudfront/laender-sperren-oder-erlauben.md) | cloudfront, geo restriction, geoblocking, geographic restrictions, land sperren, whitelist, blacklist, allow list, block list, 403, country, schweiz, ch |
| [Sicherheits-Header mitschicken](cloudfront/sicherheits-header-mitschicken.md) | cloudfront, response headers policy, security headers, hsts, strict-transport-security, content-security-policy, csp, x-frame-options, x-content-type-options, referrer-policy, cors, securityheaderspolicy |
| [Startseite festlegen (index.html)](cloudfront/startseite-festlegen-index-html.md) | cloudfront, default root object, index.html, unterordner, subdirectory, accessdenied, 403 auf startseite, ordner, url rewrite, cloudfront function, invaliddefaultrootobject, Unterordnern |
| [Webseite und API unter einer Adresse](cloudfront/webseite-und-api-unter-einer-adresse.md) | cloudfront, zwei origins, behavior, cache behavior, path pattern, /api/*, s3 und alb, mehrere ziele, reihenfolge, precedence, pfad, routing, Load, Balancer |
| [Wie lange Inhalte gespeichert bleiben (Cache, TTL)](cloudfront/wie-lange-inhalte-gespeichert-bleiben-cache-ttl.md) | cloudfront, cache policy, ttl, min ttl, default ttl, max ttl, cache-control, max-age, x-cache, hit from cloudfront, miss, cache key, query string, cachingoptimized, cachingdisabled |

## [Certificate Manager (ACM)](acm/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [HTTPS ohne eigene Domain](acm/aufgaben/https-ohne-eigene-domain.md) | zertifikat importieren, import certificate, selbstsigniert, self-signed, openssl, pem, private key, https listener, ohne domain, 443 |
| [ACM einfach erklärt](acm/einfach-erklaert.md) | acm, certificate manager, zertifikat, https, einfach erklärt, überblick, was nehme ich, welche region, unbekannte aufgabe |
| [Alarm, bevor ein bestimmtes Zertifikat abläuft](acm/alarm-bevor-ein-bestimmtes-zertifikat-ablaeuft.md) | acm, ablauf, expiry, DaysToExpiry, AWS/CertificateManager, alarm, sns, mail, zertifikat läuft ab, put-metric-alarm, INSUFFICIENT_DATA, Zertifikats |
| [Ein Zertifikat für viele Namen (Wildcard)](acm/ein-zertifikat-fuer-viele-namen-wildcard.md) | acm, wildcard, stern, *.example.com, san, subject alternative name, mehrere domains, apex, request-certificate, dns validierung, cname, InvalidChangeBatch, Wildcard-Zertifikat |
| [Festlegen, wer Zertifikate ausstellen darf (CAA)](acm/festlegen-wer-zertifikate-ausstellen-darf-caa.md) | caa, certification authority authorization, issue, issuewild, amazon.com, amazontrust.com, CAA error, one or more domain names have failed validation, dig, zertifikat failed, CAA-Eintrag |
| [Hilfe: Zertifikat wird nicht fertig (Pending validation)](acm/hilfe-zertifikat-wird-nicht-fertig-pending-validation.md) | acm, pending validation, validation timed out, failed, hängt, wartet, cname, ns, delegation, private hosted zone, caa, 72 stunden, create records in route 53 fehlt, Fehlersuche |
| [Meldung, bevor irgendein Zertifikat abläuft](acm/meldung-bevor-irgendein-zertifikat-ablaeuft.md) | acm, eventbridge, ACM Certificate Approaching Expiration, ACM Certificate Expired, Renewal Action Required, aws.acm, DaysBeforeExpiry, put-account-configuration, sns, mail, ablauf, Zertifikate |
| [Selbst hochgeladenes Zertifikat erneuern](acm/selbst-hochgeladenes-zertifikat-erneuern.md) | acm, reimport, import-certificate, importiert, imported, ablauf, erneuern, gleiche arn, openssl, pem, private key, zertifikatskette, chain, fileb, Importiertes |
| [Wo wird ein Zertifikat benutzt?](acm/wo-wird-ein-zertifikat-benutzt.md) | acm, suchen, liste, InUseBy, in use, verwendung, search-certificates, list-certificates, zertifikat fehlt, alle regionen, unbenutzt, ecdsa wird nicht angezeigt |
| [Zertifikat am Load Balancer austauschen](acm/zertifikat-am-load-balancer-austauschen.md) | acm, alb, load balancer, zertifikat wechseln, change default, default certificate, modify-listener, sni, listener certificate, altes zertifikat wird noch ausgeliefert, ohne unterbruch |
| [Zertifikat bei einer API benutzen](acm/zertifikat-bei-einer-api-benutzen.md) | acm, api gateway, custom domain name, regional, edge-optimized, region, zertifikat tauschen, update-domain-name, create-domain-name, tls 1.2, AWSServiceRoleForAPIGateway |
| [Zertifikat bestätigen, wenn DNS nicht bei AWS liegt](acm/zertifikat-bestaetigen-wenn-dns-nicht-bei-aws-liegt.md) | acm, cname, fremder dns, externer provider, registrar, godaddy, infomaniak, cloudflare, dns validierung, export to csv, doppelter domainname, unterstrich, pending validation, Route |
| [Zertifikat für CloudFront holen](acm/zertifikat-fuer-cloudfront-holen.md) | acm, cloudfront, us-east-1, n. virginia, zertifikat fehlt in auswahl, falsche region, viewer certificate, custom ssl certificate, InvalidViewerCertificate, zweite region |
| [Zertifikat für HTTPS holen](acm/zertifikat-fuer-https-holen.md) | acm, certificate manager, zertifikat, certificate, tls, ssl, https, dns validierung, dns validation, cname, route 53, us-east-1, pending validation, issued |
| [Zertifikat lässt sich nicht löschen](acm/zertifikat-laesst-sich-nicht-loeschen.md) | acm, löschen, ResourceInUseException, in use, InUseBy, delete-certificate, listener, distribution, custom domain, zertifikat lässt sich nicht löschen, Verwendung |
| [Zertifikat mit einer Vorlage erstellen (CloudFormation)](acm/zertifikat-mit-einer-vorlage-erstellen-cloudformation.md) | acm, cloudformation, AWS::CertificateManager::Certificate, DomainValidationOptions, HostedZoneId, CREATE_IN_PROGRESS, stack hängt, automatisch validieren |
| [Zertifikat per E-Mail bestätigen](acm/zertifikat-per-e-mail-bestaetigen.md) | acm, email validation, e-mail validierung, eingestellt, deprecated, admin@, postmaster@, wechsel auf dns, update-certificate-options, list-certificate-domain-validations, resend-validation-email, No Available Contacts |

## [API Gateway](api-gateway/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [API zum Speichern, Lesen und Löschen](api-gateway/aufgaben/api-zum-speichern-lesen-und-loeschen.md) | api, crud, http api, routen, put, get, delete, items, lambda, dynamodb, serverless, routekey, internal server error |
| [API Gateway einfach erklärt](api-gateway/einfach-erklaert.md) | api gateway, api, einfach erklärt, überblick, http api oder rest api, route, stage, welcher schutz, unbekannte aufgabe |
| [Alle Aufrufe der API aufschreiben (Access Logs)](api-gateway/alle-aufrufe-der-api-aufschreiben-access-logs.md) | access log, logging, cloudwatch logs, log group, $context, integrationErrorMessage, cloudwatchRoleArn, CloudWatch Logs role ARN must be set, execution logging, wer hat aufgerufen |
| [API gibt eine feste Antwort (Mock)](api-gateway/api-gibt-eine-feste-antwort-mock.md) | mock, mock integration, ohne lambda, feste antwort, platzhalter, health check, statusCode, mapping template, put-integration-response, integration response, Mock-Integration, Backend |
| [API legt Anfragen direkt in eine Queue](api-gateway/api-legt-anfragen-direkt-in-eine-queue.md) | sqs, SQS-SendMessage, first-class integration, ohne lambda, aws service integration, integration-subtype, credentials-arn, queue, entkoppeln, MessageBody |
| [API mit mehr Funktionen erstellen (REST API)](api-gateway/api-mit-mehr-funktionen-erstellen-rest-api.md) | api gateway, rest api, resource, ressource, method, methode, lambda proxy, AWS_PROXY, deployment, stage, prod, invoke url, 502 bad gateway, enable cors, test-invoke-method, Methoden, GET/POST, Lambda-Proxy |
| [API mit Schlüssel und Limit pro Kunde (API Key)](api-gateway/api-mit-schluessel-und-limit-pro-kunde-api-key.md) | api key, usage plan, x-api-key, quota, throttle, rate, burst, 403 forbidden, 429, Limit Exceeded, apiKeyRequired, kontingent, kunde |
| [API unter eigenem Namen erreichbar machen](api-gateway/api-unter-eigenem-namen-erreichbar-machen.md) | custom domain name, eigene domain, api.example.com, api mapping, base path, alias record, regional, zertifikat, disable execute-api endpoint, 403, 404, HTTP |
| [Benutzer müssen sich an der API anmelden (Cognito)](api-gateway/benutzer-muessen-sich-an-der-api-anmelden-cognito.md) | jwt, cognito, user pool, app client, access token, bearer, issuer, audience, 401 unauthorized, www-authenticate, invalid_token, login, initiate-auth, Authorizer |
| [Einfache API mit einer Funktion dahinter (HTTP API)](api-gateway/einfache-api-mit-einer-funktion-dahinter-http-api.md) | api gateway, http api, apigatewayv2, lambda integration, route, GET, POST, cors, $default stage, auto deploy, invoke url, payload format 2.0, routeKey, 403, 500, Lambda-Integration, Routen, GET/POST |
| [Falsche Eingaben an die API abweisen (Model)](api-gateway/falsche-eingaben-an-die-api-abweisen-model.md) | request validation, request validator, model, json schema, 400 bad request, Invalid request body, Missing required request parameters, pflichtfeld, eingabe prüfen, Anfrage |
| [Hilfe: API meldet 403, 500 oder 502](api-gateway/hilfe-api-meldet-403-500-oder-502.md) | 403 forbidden, Missing Authentication Token, 500 internal server error, 502 bad gateway, 504 endpoint request timed out, 401, 404, 429, Malformed Lambda proxy response, add-permission, Fehlersuche |
| [Neue API-Version zuerst für wenige (Canary)](api-gateway/neue-api-version-zuerst-fuer-wenige-canary.md) | stage variable, stageVariables, canary, canary release, percentTraffic, stageVariableOverrides, promote canary, schrittweise ausrollen, neue version testen, lambda alias, Stage-Variablen |
| [Nur AWS-Benutzer dürfen die API aufrufen (IAM)](api-gateway/nur-aws-benutzer-duerfen-die-api-aufrufen-iam.md) | iam authorization, AWS_IAM, sigv4, signieren, execute-api:Invoke, 403 forbidden, Missing Authentication Token, curl aws-sigv4, rolle darf api aufrufen |
| [Webseite darf die API aufrufen (CORS)](api-gateway/webseite-darf-die-api-aufrufen-cors.md) | cors, Access-Control-Allow-Origin, preflight, options, blocked by cors policy, Cross-Origin Request Blocked, enable cors, mock, gateway response, browser fehler, HTTP, REST |
| [Zu viele Anfragen bremsen (Throttling)](api-gateway/zu-viele-anfragen-bremsen-throttling.md) | throttling, rate limit, burst, 429, Too Many Requests, drosseln, begrenzen, ThrottlingRateLimit, ThrottlingBurstLimit, stage, route, überlast |
| [Zugang zur API selber prüfen (Lambda Authorizer)](api-gateway/zugang-zur-api-selber-pruefen-lambda-authorizer.md) | lambda authorizer, custom authorizer, token prüfen, isAuthorized, simple response, authorizer payload format 2.0, 401 unauthorized, 403 forbidden, 500, authorizerResultTtlInSeconds |

## [S3](s3/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Gelöschte Datei zurückholen](s3/aufgaben/geloeschte-datei-zurueckholen.md) | versioning, versionierung, delete marker, löschmarkierung, wiederherstellen, alte version, versionen anzeigen, versehentlich gelöscht |
| [S3 einfach erklärt](s3/einfach-erklaert.md) | s3, einfach erklärt, überblick, bucket, speicher, dateien ablegen, was nehme ich, unbekannte aufgabe |
| [Alte Dateien automatisch löschen oder verschieben (Lifecycle)](s3/alte-dateien-automatisch-loeschen-oder-verschieben-lifecycle.md) | s3, lifecycle, lebenszyklus, transition, glacier, standard-ia, expiration, ablauf, noncurrent version, alte versionen, multipart, präfix, kosten, Lifecycle-Regel, Übergang |
| [Andere Webseite darf Dateien laden (CORS)](s3/andere-webseite-darf-dateien-laden-cors.md) | s3, cors, cross-origin, browser, javascript, fetch, upload aus webseite, allowed origins, preflight, options, Access-Control-Allow-Origin, CORS is not enabled for this bucket, This CORS request is not allowed, put-bucket-cors |
| [Bei neuer Datei etwas starten (Event)](s3/bei-neuer-datei-etwas-starten-event.md) | s3, event notification, ereignis, objectcreated, trigger, lambda, sqs, queue, präfix, suffix, add-permission, queue policy, put-bucket-notification-configuration |
| [Bucket für ein anderes Konto freigeben](s3/bucket-fuer-ein-anderes-konto-freigeben.md) | s3, cross-account, anderes konto, fremdes konto, kontoübergreifend, bucket policy, principal, AccessDenied, kms:Decrypt, bucket owner enforced, AWS-Konto |
| [Bucket löschen, auch mit alten Versionen](s3/bucket-loeschen-auch-mit-alten-versionen.md) | s3, bucket löschen, bucket leeren, empty bucket, BucketNotEmpty, versionen löschen, delete marker, versioning, list-object-versions, delete-objects, rb force, multipart |
| [Bucket nur mit HTTPS erlauben](s3/bucket-nur-mit-https-erlauben.md) | s3, bucket policy, https, tls, http verbieten, aws:SecureTransport, encryption in transit, verschlüsselung unterwegs, deny, AccessDenied, put-bucket-policy, s3-bucket-ssl-requests-only |
| [Dateien automatisch in zweiten Bucket kopieren (Replikation)](s3/dateien-automatisch-in-zweiten-bucket-kopieren-replikation.md) | s3, replikation, replication, crr, srr, cross-region, zweiter bucket, kopie, replication rule, iam rolle, versioning, replicationstatus, delete marker |
| [Dateien gegen Löschen sperren (Object Lock)](s3/dateien-gegen-loeschen-sperren-object-lock.md) | s3, object lock, worm, retention, aufbewahrung, governance, compliance, legal hold, löschschutz, ransomware, unveränderbar, bypass-governance-retention, put-object-lock-configuration, AccessDenied |
| [Ganzen Ordner hochladen (Sync)](s3/ganzen-ordner-hochladen-sync.md) | s3, sync, aws s3 sync, ordner hochladen, ordner herunterladen, abgleichen, spiegeln, backup, delete, dryrun, exclude, include, exact-timestamps, Bucket |
| [Günstiger speichern (Speicherklasse)](s3/guenstiger-speichern-speicherklasse.md) | s3, storage class, speicherklasse, standard-ia, one zone-ia, intelligent-tiering, glacier, deep archive, archiv, restore, wiederherstellen, kosten sparen, InvalidObjectState, restore-object |
| [Link, der nach einer Zeit abläuft (Presigned URL)](s3/link-der-nach-einer-zeit-ablaeuft-presigned-url.md) | s3, presigned url, presign, vorsigniert, temporärer link, download link, teilen, share, expires-in, ablaufzeit, privat, getobject, Objekt |
| [Nur einen Ordner öffentlich machen](s3/nur-einen-ordner-oeffentlich-machen.md) | s3, öffentlich, public read, public access, block public access, bucket policy, präfix, ordner freigeben, anonym lesen, AccessDenied, 403, BlockPublicPolicy, RestrictPublicBuckets |
| [Privaten Bucket erstellen (Versionen, Verschlüsselung)](s3/privaten-bucket-erstellen-versionen-verschluesselung.md) | s3, bucket, privat, block public access, versioning, versionierung, default encryption, sse-kms, kms, bucket key, verschlüsselung, create-bucket |
| [Webseite direkt aus S3 zeigen](s3/webseite-direkt-aus-s3-zeigen.md) | s3, static website hosting, statische webseite, website endpoint, index document, index.html, error document, öffentlich, public read, bucket policy, block public access, s3-website |
| [Wer hat auf den Bucket zugegriffen? (Access Logs)](s3/wer-hat-auf-den-bucket-zugegriffen-access-logs.md) | s3, server access logging, access logs, zugriffsprotokoll, wer hat zugegriffen, logging.s3.amazonaws.com, target bucket, put-bucket-logging, InvalidTargetBucketForLogging |

## [RDS](rds/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Datenbank mit einer Kopie entlasten](rds/aufgaben/datenbank-mit-einer-kopie-entlasten.md) | read replica, lesereplikat, leselast, nur lesen, replikation, multi-az unterschied, backup retention, replica lag, promote |
| [RDS einfach erklärt](rds/einfach-erklaert.md) | rds, datenbank, einfach erklärt, überblick, multi-az oder read replica, aurora, snapshot, backup, welche datenbank, unbekannte aufgabe |
| [Aurora-Datenbank erstellen](rds/aurora-datenbank-erstellen.md) | aurora, aurora cluster, aurora postgresql, aurora mysql, serverless v2, acu, writer, reader, cluster endpoint, reader endpoint, failover, db.serverless, create-db-cluster, Aurora-Cluster |
| [Ausfall der Datenbank testen (Failover)](rds/ausfall-der-datenbank-testen-failover.md) | rds, failover, multi-az, reboot with failover, force-failover, standby, ausfallzeit, downtime messen, events, multi-az instance failover completed, availability zone wechsel, endpoint, Multi-AZ-Failover |
| [Ausfallsichere Datenbank erstellen (Multi-AZ)](rds/ausfallsichere-datenbank-erstellen-multi-az.md) | rds, create database, postgresql, mysql, multi-az, standby, private subnetze, public access no, manage master credentials, secrets manager, verschlüsselung, kms, db instance, create-db-instance, RDS-Datenbank, Passwort |
| [Bestehende Datenbank verschlüsseln](rds/bestehende-datenbank-verschluesseln.md) | rds, verschlüsselung, encryption at rest, storage encrypted, kms, unverschlüsselt, nachträglich, snapshot, kms key wechseln, restore-db-instance-from-db-snapshot, aws/rds, Unverschlüsselte |
| [Daten in die Datenbank laden (Dump)](rds/daten-in-die-datenbank-laden-dump.md) | rds, dump, import, migration, sql datei, pg_dump, psql, pg_restore, mysqldump, mysql, datenbank umziehen, daten laden, createdb, must be owner, access denied super, PostgreSQL |
| [Datenbank auf eine frühere Uhrzeit zurücksetzen](rds/datenbank-auf-eine-fruehere-uhrzeit-zuruecksetzen.md) | rds, automated backups, automatische sicherung, backup retention period, aufbewahrung, pitr, point-in-time, zeitpunkt wiederherstellen, LatestRestorableTime, restore-db-instance-to-point-in-time, Point-in-Time-Restore |
| [Datenbank grösser machen](rds/datenbank-groesser-machen.md) | rds, scale up, instance class, instanzklasse, grösser machen, speicher vergrössern, allocated storage, storage autoscaling, max-allocated-storage, gp3, storage-optimization, storage-full, PendingModifiedValues |
| [Datenbank von Hand sichern (Snapshot)](rds/datenbank-von-hand-sichern-snapshot.md) | rds, snapshot, db snapshot, backup, sicherung, restore, wiederherstellen, restore from snapshot, neue instanz, create-db-snapshot, restore-db-instance-from-db-snapshot, Manuellen |
| [Einstellungen der Datenbank ändern (Parameter Group)](rds/einstellungen-der-datenbank-aendern-parameter-group.md) | rds, parameter group, db parameter group, datenbank einstellung, max_connections, log_min_duration_statement, statisch, dynamisch, static, dynamic, pending-reboot, neustart, family, modify-db-parameter-group, Werte |
| [Logs der Datenbank ansehen (CloudWatch)](rds/logs-der-datenbank-ansehen-cloudwatch.md) | rds, logs, cloudwatch logs, log exports, postgresql log, slow query log, slowquery, langsame abfragen, error log, enable-log-types, log_min_duration_statement, cloudwatch-logs-export-configuration, Datenbank-Logs |
| [Netz und Firewall für die Datenbank vorbereiten](rds/netz-und-firewall-fuer-die-datenbank-vorbereiten.md) | rds, db subnet group, subnetzgruppe, private subnetze, zwei az, security group, sg-referenz, nur von app-sg, port 5432, port 3306, postgresql, mysql, datenbank netzwerk |
| [Nur verschlüsselte Verbindungen erlauben (TLS)](rds/nur-verschluesselte-verbindungen-erlauben-tls.md) | rds, tls, ssl, verschlüsselte verbindung, encryption in transit, rds.force_ssl, require_secure_transport, sslmode, verify-full, global-bundle.pem, zertifikat, no pg_hba.conf entry, error 3159, Datenbank |
| [Ohne Passwort an der Datenbank anmelden (IAM)](rds/ohne-passwort-an-der-datenbank-anmelden-iam.md) | rds, iam authentication, iam db auth, ohne passwort, token, rds-db:connect, rds_iam, AWSAuthenticationPlugin, generate-db-auth-token, PAM authentication failed, Mit |
| [Vom Server auf die Datenbank verbinden](rds/vom-server-auf-die-datenbank-verbinden.md) | rds, verbindung testen, connect, ec2, psql, mysql client, endpoint, port 5432, port 3306, secrets manager, get-secret-value, session manager, timeout, security group, verification, RDS-Datenbank |
| [Zu viele Verbindungen: RDS Proxy davor](rds/zu-viele-verbindungen-rds-proxy-davor.md) | rds proxy, lambda, connection pool, verbindungen, too many connections, remaining connection slots, create-db-proxy, register-db-proxy-targets, iam auth, PENDING_PROXY_CAPACITY, rds-db:connect, pg8000, Datenbank |

## [DynamoDB](dynamodb/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Alle Bestellungen eines Kunden finden](dynamodb/aufgaben/alle-bestellungen-eines-kunden-finden.md) | query statt scan, gsi, global secondary index, partition key, sort key, bestellungen, kunde, status, begins_with, projection, Tabelle |
| [DynamoDB einfach erklärt](dynamodb/einfach-erklaert.md) | dynamodb, nosql, tabelle, einfach erklärt, überblick, partition key, sort key, query oder scan, welche einstellung, unbekannte aufgabe |
| [Alte Einträge automatisch löschen (TTL)](dynamodb/alte-eintraege-automatisch-loeschen-ttl.md) | dynamodb, ttl, time to live, ablauf, ablaufzeit, expiration, epoch, unix zeit, sekunden, update-time-to-live, describe-time-to-live, automatisch löschen, session, Items |
| [Bei Änderung in der Tabelle etwas starten (Streams)](dynamodb/bei-aenderung-in-der-tabelle-etwas-starten-streams.md) | dynamodb, streams, stream, change data capture, new and old images, stream view type, latest stream arn, shard, get-records, lambda trigger, event source mapping, starting position |
| [Bezahlen pro Zugriff oder fest (On-demand, Provisioned)](dynamodb/bezahlen-pro-zugriff-oder-fest-on-demand-provisioned.md) | dynamodb, kapazität, capacity mode, on-demand, provisioned, billing mode, PAY_PER_REQUEST, rcu, wcu, auto scaling, throttling, ProvisionedThroughputExceededException, application-autoscaling, Zwischen |
| [CSV-Datei in eine Tabelle laden (Import)](dynamodb/csv-datei-in-eine-tabelle-laden-import.md) | dynamodb, import from s3, csv, import-table, daten importieren, migration, neue tabelle, ItemValidationError, /aws-dynamodb/imports, header, trennzeichen |
| [Einträge anlegen, suchen, ändern, löschen](dynamodb/eintraege-anlegen-suchen-aendern-loeschen.md) | dynamodb, item, put-item, get-item, query, scan, update-item, delete-item, batch-write-item, key-condition-expression, begins_with, gsi abfragen, expression-attribute-names, reserved word, condition-expression, Items |
| [Tabelle auf eine frühere Uhrzeit zurücksetzen (PITR)](dynamodb/tabelle-auf-eine-fruehere-uhrzeit-zuruecksetzen-pitr.md) | dynamodb, pitr, point-in-time recovery, continuous backups, backup, restore, wiederherstellen, update-continuous-backups, restore-table-to-point-in-time, recovery period, latest restorable time, neue tabelle |
| [Tabelle erstellen (Schlüssel und Index)](dynamodb/tabelle-erstellen-schluessel-und-index.md) | dynamodb, tabelle, create-table, partition key, sort key, hash, range, gsi, global secondary index, projection, on-demand, pay_per_request, attribute definitions, key schema |
| [Tabelle in zwei Regionen (Global Table)](dynamodb/tabelle-in-zwei-regionen-global-table.md) | dynamodb, global table, globale tabelle, replica, zweite region, multi-region, replikation, disaster recovery, replica-updates, AWSServiceRoleForDynamoDBReplication, last writer wins |
| [Tabelle nach S3 kopieren (Export)](dynamodb/tabelle-nach-s3-kopieren-export.md) | dynamodb, export to s3, export-table-to-point-in-time, daten exportieren, sicherung nach s3, json.gz, athena, incremental export, PointInTimeRecoveryUnavailableException, pitr |
| [Tabelle nur aus dem eigenen Netz erreichbar (Gateway Endpoint)](dynamodb/tabelle-nur-aus-dem-eigenen-netz-erreichbar-gateway-endpoint.md) | dynamodb, gateway endpoint, vpc endpoint, privat, ohne nat, ohne internet, aws:SourceVpce, resource-based policy, ressourcenrichtlinie, route table, prefix list, put-resource-policy, explicit deny |
| [Tabelle von Hand sichern (Backup)](dynamodb/tabelle-von-hand-sichern-backup.md) | dynamodb, backup, on-demand backup, sicherung, restore, wiederherstellen, create-backup, restore-table-from-backup, TableAlreadyExistsException, BackupInUseException |
| [Viele Einträge auf einmal laden (JSON)](dynamodb/viele-eintraege-auf-einmal-laden-json.md) | dynamodb, batch-write-item, batch write, viele items, json datei, daten laden, testdaten, seed, UnprocessedItems, batch_writer, boto3, 25 items, float types are not supported, JSON-Datei |
| [Vorhandenes nicht überschreiben (Bedingung)](dynamodb/vorhandenes-nicht-ueberschreiben-bedingung.md) | dynamodb, condition expression, bedingtes schreiben, conditional write, attribute_not_exists, überschreiben verhindern, optimistic locking, version, ConditionalCheckFailedException, the conditional request failed, Nur |
| [Zahl hochzählen (Zähler)](dynamodb/zahl-hochzaehlen-zaehler.md) | dynamodb, zähler, counter, atomic counter, update expression, add, set, if_not_exists, hochzählen, inkrementieren, besucherzähler, update-item, return-values, UPDATED_NEW |
| [Zwei Änderungen: alles oder nichts (Transaktion)](dynamodb/zwei-aenderungen-alles-oder-nichts-transaktion.md) | dynamodb, transaktion, transaction, transact-write-items, TransactWriteItems, alles oder nichts, acid, atomar, TransactionCanceledException, ConditionalCheckFailed, client request token, lagerbestand |

## [Step Functions](step-functions/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Ablauf mit Entscheidung](step-functions/aufgaben/ablauf-mit-entscheidung.md) | step functions, state machine, zustandsautomat, workflow, choice, task, lambda invoke, pass, succeed, fail, asl, jsonpath, bestellung prüfen |
| Üben: [Bei Fehler nochmals versuchen](step-functions/aufgaben/bei-fehler-nochmals-versuchen.md) | retry, catch, wiederholen, fehlerbehandlung, states.all, backoffrate, maxattempts, intervalseconds, sns publish, benachrichtigung bei fehler, Schritt |
| [Step Functions einfach erklärt](step-functions/einfach-erklaert.md) | step functions, einfach erklärt, überblick, state machine, ablauf, workflow, mehrere schritte, orchestrierung, standard oder express, serverless, unbekannte aufgabe |
| [Ablauf automatisch starten (Ereignis, Zeitplan)](step-functions/ablauf-automatisch-starten-ereignis-zeitplan.md) | step functions, eventbridge, regel, rule, scheduler, zeitplan, cron, automatisch starten, states:StartExecution, trigger, events.amazonaws.com, scheduler.amazonaws.com, Machine |
| [Ablauf über eine Webadresse starten (API)](step-functions/ablauf-ueber-eine-webadresse-starten-api.md) | step functions, api gateway, http api, rest api, startexecution, StepFunctions-StartExecution, StartSyncExecution, first-class integration, post, curl, states:StartExecution, apigateway.amazonaws.com, Machine, Lambda |
| [Ablauf zusammenklicken (Weiche, Funktionen, Fehler)](step-functions/ablauf-zusammenklicken-weiche-funktionen-fehler.md) | step functions, jsonpath, choice, resultpath, resultselector, outputpath, payload, catch, catcher, fallback state, States.ALL, nutzlast, entwerfen, workflow studio, daten verloren |
| [Container starten und auf das Ende warten](step-functions/container-starten-und-auf-das-ende-warten.md) | step functions, ecs runtask, runTask.sync, fargate, container job, batch, iam:PassRole, StepFunctionsGetEventsForECSTaskRule, events:PutRule, ecs:RunTask, auf task warten, ECS-Task |
| [Ersten Ablauf erstellen (State Machine)](step-functions/ersten-ablauf-erstellen-state-machine.md) | step functions, state machine, zustandsautomat, workflow, asl, amazon states language, pass, succeed, start-execution, create-state-machine, workflow studio, standard, querylanguage, jsonata, erste schritte |
| [Funktion im Ablauf aufrufen (Lambda)](step-functions/funktion-im-ablauf-aufrufen-lambda.md) | step functions, lambda invoke, task, payload, arn:aws:states:::lambda:invoke, retry, lambda:InvokeFunction, States.TaskFailed, AccessDeniedException, funktion aufrufen |
| [Hilfe: Ablauf ist fehlgeschlagen](step-functions/hilfe-ablauf-ist-fehlgeschlagen.md) | step functions, fehlersuche, failed, execution failed, States.TaskFailed, States.Runtime, States.Timeout, States.Permissions, AccessDeniedException, get-execution-history, redrive, ausführung fehlgeschlagen, hängt, running |
| [Im Ablauf warten (Wait)](step-functions/im-ablauf-warten-wait.md) | step functions, wait, warten, pause, seconds, timestamp, zeitpunkt, verzögerung, delay, utc, iso 8601, Sekunden |
| [In eine Tabelle schreiben ohne Lambda](step-functions/in-eine-tabelle-schreiben-ohne-lambda.md) | step functions, dynamodb putitem, getitem, updateitem, arn:aws:states:::dynamodb:putItem, ohne lambda, ConditionalCheckFailedException, dynamodb:PutItem, attribute_not_exists, eintrag speichern |
| [Jeden Eintrag einer Liste verarbeiten (Map)](step-functions/jeden-eintrag-einer-liste-verarbeiten-map.md) | step functions, map, inline map, liste, array, schleife, for each, items, itemprocessor, itemselector, maxconcurrency, iteration |
| [Kurzer, günstiger Ablauf (Express)](step-functions/kurzer-guenstiger-ablauf-express.md) | step functions, express, standard oder express, logging, cloudwatch logs, start-sync-execution, vendedlogs, logging-configuration, log level all error fatal, logs:CreateLogDelivery, not authorized to access the Log Destination, Express-Workflow |
| [Mehrere Schritte gleichzeitig (Parallel)](step-functions/mehrere-schritte-gleichzeitig-parallel.md) | step functions, parallel, branches, gleichzeitig, zweige, zusammenführen, merge, catch, States.ALL, asl |
| [Nachricht schicken ohne Lambda (SNS, SQS)](step-functions/nachricht-schicken-ohne-lambda-sns-sqs.md) | step functions, sns publish, sqs sendmessage, arn:aws:states:::sns:publish, arn:aws:states:::sqs:sendMessage, ohne lambda, direkte integration, sns:Publish, sqs:SendMessage, mail senden |
| [Warten, bis jemand Ja sagt (Task Token)](step-functions/warten-bis-jemand-ja-sagt-task-token.md) | step functions, task token, waitForTaskToken, callback, freigabe, bestätigung, approval, send-task-success, send-task-failure, SendTaskSuccess, States.Timeout, mensch entscheidet, Auf |
| [Wenn, dann: Weg wählen (Choice)](step-functions/wenn-dann-weg-waehlen-choice.md) | step functions, choice, verzweigung, bedingung, condition, if else, entscheidung, default, exists, und, oder, jsonata, States.NoChoiceMatched, fail, Verzweigen |
| [Werte an den nächsten Schritt geben (Variablen)](step-functions/werte-an-den-naechsten-schritt-geben-variablen.md) | step functions, jsonata, variablen, assign, output, arguments, $states.input, $states.result, $states.context, daten weitergeben, umformen, jsonpath, querylanguage, States.QueryEvaluationError, Schritten |

## [EventBridge und Scheduler](eventbridge/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Funktion zu einer festen Zeit starten](eventbridge/aufgaben/funktion-zu-einer-festen-zeit-starten.md) | eventbridge scheduler, zeitplan, schedule, einmalig, at, cron, rate, zeitzone, europe/zurich, scheduler.amazonaws.com, flexible time window |
| Üben: [Mail, wenn ein Server stoppt](eventbridge/aufgaben/mail-wenn-ein-server-stoppt.md) | event pattern, ereignismuster, ec2 instance state-change notification, stopped, terminated, sns, regel, rule, benachrichtigung, EC2-Instanz |
| [EventBridge einfach erklärt](eventbridge/einfach-erklaert.md) | eventbridge, einfach erklärt, überblick, ereignis, event, regel, zeitplan, scheduler, automatisch reagieren, serverless, unbekannte aufgabe |
| [Auf ein Ereignis reagieren (Regel)](eventbridge/auf-ein-ereignis-reagieren-regel.md) | eventbridge, regel, rule, event pattern, ereignismuster, s3 object created, aws.s3, detail-type, put-rule, put-targets, test-event-pattern, queue policy, eventbridge auf bucket aktivieren, EventBridge-Regel, Beispiel, S3-Upload |
| [Eigene Ereignisse senden (Event Bus)](eventbridge/eigene-ereignisse-senden-event-bus.md) | eventbridge, event bus, custom event bus, eigener bus, put-events, event senden, source, detail-type, detail, regel auf bus, event-bus-name, FailedEntryCount, custom event, Eigenen |
| [Ereignisse an anderes Konto oder Region schicken](eventbridge/ereignisse-an-anderes-konto-oder-region-schicken.md) | eventbridge, cross account, cross region, anderes konto, andere region, event bus policy, put-permission, events:PutEvents, zentraler bus, AccessDeniedException |
| [Ereignisse ansehen (in Logs schreiben)](eventbridge/ereignisse-ansehen-in-logs-schreiben.md) | eventbridge, cloudwatch logs, log group, events mitschreiben, debug, put-resource-policy, resource policy, /aws/events, ec2 state change, events ansehen, Regel |
| [Ereignisse aufheben und nochmals abspielen](eventbridge/ereignisse-aufheben-und-nochmals-abspielen.md) | eventbridge, archive, archiv, replay, nochmals abspielen, wiederholen, start-replay, create-archive, replay-name, retention, events verloren |
| [Etwas einmal zu einer bestimmten Zeit starten](eventbridge/etwas-einmal-zu-einer-bestimmten-zeit-starten.md) | eventbridge scheduler, einmalig, one-time schedule, at, zeitzone, europe/zurich, action-after-completion, delete, erinnerung, sommerzeit, scheduler.amazonaws.com |
| [Etwas regelmässig starten (Zeitplan)](eventbridge/etwas-regelmaessig-starten-zeitplan.md) | eventbridge, zeitplan, schedule, cron, rate, scheduled rule, eventbridge scheduler, put-rule, put-targets, create-schedule, täglich, alle 5 minuten, utc, zeitzone |
| [Filter zum Abschreiben (Event Pattern)](eventbridge/filter-zum-abschreiben-event-pattern.md) | eventbridge, event pattern, filter, prefix, suffix, anything-but, numeric, exists, wildcard, equals-ignore-case, cidr, or, oder, und, test-event-pattern, InvalidEventPatternException |
| [Fremde Webadresse aufrufen (Webhook)](eventbridge/fremde-webadresse-aufrufen-webhook.md) | eventbridge, api destination, webhook, http endpunkt, connection, api key, x-api-key, events:InvokeApiDestination, externer dienst, post, slack, https aufrufen |
| [Hilfe: Regel startet nicht](eventbridge/hilfe-regel-startet-nicht.md) | eventbridge, fehlersuche, regel löst nicht aus, rule not triggered, failedinvocations, matchedevents, triggeredrules, target wird nicht aufgerufen, event kommt nicht an, disabled, test-event-pattern |
| [Lesbare Mail statt JSON (Input Transformer)](eventbridge/lesbare-mail-statt-json-input-transformer.md) | eventbridge, input transformer, inputpathsmap, inputtemplate, lesbare mail, nachricht umformen, text statt json, put-targets, sns |
| [Mail, wenn eine Datei kommt oder gelöscht wird](eventbridge/mail-wenn-eine-datei-kommt-oder-geloescht-wird.md) | eventbridge, s3, object created, object deleted, upload, löschen, hochladen, event notification, eventbridgeconfiguration, mail, sns, prefix, suffix, dateigrösse |
| [Nachricht aus Queue startet einen Ablauf (Pipe)](eventbridge/nachricht-aus-queue-startet-einen-ablauf-pipe.md) | eventbridge pipes, pipe, sqs, step functions, fire_and_forget, create-pipe, pipes.amazonaws.com, queue startet workflow, ohne lambda, filter |
| [Nicht zugestellte Ereignisse aufheben (DLQ)](eventbridge/nicht-zugestellte-ereignisse-aufheben-dlq.md) | eventbridge, dlq, dead letter queue, retry, wiederholen, maximumretryattempts, maximumeventageinseconds, NO_PERMISSIONS, verlorene events, failedinvocations, zustellung fehlgeschlagen, Regel, Dead-Letter-Queue |
| [Server abends aus, morgens ein](eventbridge/server-abends-aus-morgens-ein.md) | eventbridge scheduler, ec2 stoppen, ec2 starten, stopinstances, startinstances, kosten sparen, feierabend, cron, universal target, aws-sdk:ec2:stopInstances, automatisch ausschalten, Lambda |

## [SQS](sqs/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Feste Reihenfolge ohne Doppelte](sqs/aufgaben/feste-reihenfolge-ohne-doppelte.md) | fifo queue, .fifo, reihenfolge, message group id, deduplication id, content based deduplication, genau einmal, doppelte nachricht, Nachrichten |
| [SQS einfach erklärt](sqs/einfach-erklaert.md) | sqs, queue, warteschlange, einfach erklärt, überblick, entkoppeln, decouple, puffer, standard oder fifo, sqs oder sns, unbekannte aufgabe |
| [Alarm, wenn die Queue voll wird](sqs/alarm-wenn-die-queue-voll-wird.md) | sqs, cloudwatch alarm, queue länge, backlog, ApproximateNumberOfMessagesVisible, ApproximateAgeOfOldestMessage, dlq alarm, QueueName, INSUFFICIENT_DATA |
| [Anderes Konto darf die Queue benutzen](sqs/anderes-konto-darf-die-queue-benutzen.md) | sqs, cross-account, anderes konto, queue policy, principal, AccessDenied, sqs:SendMessage, get-queue-url, queue-owner-aws-account-id |
| [Auf Nachrichten warten statt dauernd fragen (Long Polling)](sqs/auf-nachrichten-warten-statt-dauernd-fragen-long-polling.md) | sqs, long polling, short polling, ReceiveMessageWaitTimeSeconds, WaitTimeSeconds, receive message wait time, leere antworten, NumberOfEmptyReceives, kosten senken |
| [Hilfe: Nachrichten fehlen oder kommen doppelt](sqs/hilfe-nachrichten-fehlen-oder-kommen-doppelt.md) | sqs, fehlersuche, nachricht weg, nachricht verschwindet, doppelt, leere antwort, in flight, retention, duplikat, receive count, queue leer, AccessDenied |
| [Kaputte Nachrichten aufheben (Dead-Letter Queue)](sqs/kaputte-nachrichten-aufheben-dead-letter-queue.md) | sqs, queue, standard queue, dead-letter queue, dlq, redrive policy, maxReceiveCount, deadLetterTargetArn, redrive, kaputte nachricht, retention, Standard-Queue |
| [Kaputte Nachrichten nochmals versuchen (Redrive)](sqs/kaputte-nachrichten-nochmals-versuchen-redrive.md) | sqs, dlq, redrive, start dlq redrive, start-message-move-task, list-message-move-tasks, zurückschieben, dead-letter queue leeren, StartMessageMoveTask |
| [Mehrere Nachrichten auf einmal (Batch)](sqs/mehrere-nachrichten-auf-einmal-batch.md) | sqs, batch, send-message-batch, delete-message-batch, SendMessageBatch, 10 nachrichten, durchsatz, weniger aufrufe, BatchRequestTooLong, TooManyEntriesInBatchRequest, Bis |
| [Nachricht wird doppelt verarbeitet (Visibility Timeout)](sqs/nachricht-wird-doppelt-verarbeitet-visibility-timeout.md) | sqs, visibility timeout, doppelt verarbeitet, change-message-visibility, in flight, VisibilityTimeout, lambda timeout sechsfach, nachricht verlängern, freigeben |
| [Nachrichten senden, abholen, löschen](sqs/nachrichten-senden-abholen-loeschen.md) | sqs, send-message, receive-message, delete-message, receipt handle, visibility timeout, long polling, wait time, purge, nachricht löschen, queue leeren, change-message-visibility |
| [Nachrichten später zustellen (Delay)](sqs/nachrichten-spaeter-zustellen-delay.md) | sqs, delay queue, message timer, DelaySeconds, delivery delay, verzögert, später zustellen, 15 minuten, ApproximateNumberOfMessagesDelayed |
| [Queue mit fester Reihenfolge (FIFO)](sqs/queue-mit-fester-reihenfolge-fifo.md) | sqs, fifo, .fifo, reihenfolge, duplikate, message group id, deduplication id, content-based deduplication, exactly-once, MissingParameter, FIFO-Queue |
| [Queue verschlüsseln](sqs/queue-verschluesseln.md) | sqs, verschlüsselung, encryption, sse-sqs, sse-kms, kms key, KmsMasterKeyId, SqsManagedSseEnabled, KMS.AccessDeniedException, kms:GenerateDataKey, kms:Decrypt, alias/aws/sqs |
| [Server arbeitet eine Queue ab (Python)](sqs/server-arbeitet-eine-queue-ab-python.md) | sqs, ec2, worker, python, boto3, systemd, user data, consumer, instance profile, long polling, Unable to locate credentials, Python-Worker |
| [SNS und S3 dürfen in die Queue schreiben](sqs/sns-und-s3-duerfen-in-die-queue-schreiben.md) | sqs, queue policy, access policy, sqs:SendMessage, aws:SourceArn, aws:SourceAccount, s3 event notification, sns subscription, Unable to validate the following destination configurations |
| [Zusatzinfos mitschicken (Attributes)](sqs/zusatzinfos-mitschicken-attributes.md) | sqs, message attributes, metadaten, DataType, StringValue, message-attribute-names, messageAttributes, stringValue, attribut fehlt |

## [SNS](sns/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Jeder bekommt nur seine Nachrichten](sns/aufgaben/jeder-bekommt-nur-seine-nachrichten.md) | filter policy, filterrichtlinie, message attributes, messagebody, abonnement, sqs, fanout, bestellung, retoure, Empfänger |
| [SNS einfach erklärt](sns/einfach-erklaert.md) | sns, topic, verteiler, einfach erklärt, überblick, benachrichtigung, publish subscribe, pub/sub, fan-out, mail, sms, sns oder sqs, unbekannte aufgabe |
| [AWS-Dienste dürfen Nachrichten schicken (Topic Policy)](sns/aws-dienste-duerfen-nachrichten-schicken-topic-policy.md) | sns, topic policy, access policy, sns:Publish, cloudwatch.amazonaws.com, events.amazonaws.com, s3.amazonaws.com, aws:SourceAccount, set-topic-attributes, AuthorizationError, EventBridge |
| [Eine Nachricht an zwei Queues (Fan-out)](sns/eine-nachricht-an-zwei-queues-fan-out.md) | sns, sqs, fan-out, fanout, topic an queue, subscription sqs, queue policy, sqs:SendMessage, aws:SourceArn, raw message delivery, zwei queues, publish, SQS-Queues |
| [Hilfe: Mail oder Nachricht kommt nicht an](sns/hilfe-mail-oder-nachricht-kommt-nicht-an.md) | sns, fehlersuche, mail kommt nicht, PendingConfirmation, alarm ohne mail, NumberOfNotificationsFailed, NumberOfNotificationsFilteredOut, queue leer, lambda startet nicht, kms, AuthorizationError |
| [Mail und SMS mit anderem Text](sns/mail-und-sms-mit-anderem-text.md) | sns, message-structure json, message structure, default, sms kurz, email lang, sqs json, verschiedene texte, InvalidParameter, No default entry in JSON message body, Pro, Protokoll |
| [Mail verschicken (Topic mit E-Mail)](sns/mail-verschicken-topic-mit-e-mail.md) | sns, topic, subscription, abo, e-mail, email, benachrichtigung, publish, pending confirmation, bestätigen, alarm benachrichtigung, notification, SNS-Topic, E-Mail-Abo |
| [Nachricht an eine Webadresse schicken (HTTPS)](sns/nachricht-an-eine-webadresse-schicken-https.md) | sns, https, webhook, endpoint, SubscriptionConfirmation, SubscribeURL, PendingConfirmation, confirm-subscription, function url, x-amz-sns-message-type, HTTPS-Endpunkt, SNS-Topic |
| [Nachricht startet eine Funktion (Lambda)](sns/nachricht-startet-eine-funktion-lambda.md) | sns, lambda, trigger, abo, subscription, protocol lambda, add-permission, lambda:InvokeFunction, sns.amazonaws.com, resource policy, SNS-Nachricht |
| [Nachrichten in fester Reihenfolge (FIFO)](sns/nachrichten-in-fester-reihenfolge-fifo.md) | sns, sqs, fifo topic, .fifo, reihenfolge, message group id, deduplication, FifoTopic, ContentBasedDeduplication, InvalidParameter, FIFO-Topic, FIFO-Queue |
| [Nachrichten verschlüsseln (KMS)](sns/nachrichten-verschluesseln-kms.md) | sns, kms, verschlüsselung, encryption, sse, KmsMasterKeyId, alias/aws/sns, KMSAccessDeniedException, kms:GenerateDataKey, alarm kommt nicht an, SNS-Topic |
| [Nachsehen, ob die Nachricht ankam](sns/nachsehen-ob-die-nachricht-ankam.md) | sns, delivery status logging, zustellung protokollieren, SQSSuccessFeedbackRoleArn, SQSFailureFeedbackRoleArn, SuccessFeedbackSampleRate, log group sns, providerResponse, SNS-Zustellungen, Logs |
| [Nicht zugestellte Nachrichten aufheben (DLQ)](sns/nicht-zugestellte-nachrichten-aufheben-dlq.md) | sns, dlq, dead-letter queue, abo, redrive policy, RedrivePolicy, deadLetterTargetArn, zustellung fehlgeschlagen, NumberOfNotificationsFailed, SNS-Abo |
| [Nur den reinen Text zustellen (Raw Message)](sns/nur-den-reinen-text-zustellen-raw-message.md) | sns, raw message delivery, RawMessageDelivery, json hülle, envelope, Message feld, sqs body, KeyError, message attributes |
| [Nur passende Nachrichten bekommen (Filter)](sns/nur-passende-nachrichten-bekommen-filter.md) | sns, filter policy, FilterPolicy, FilterPolicyScope, MessageBody, MessageAttributes, nachricht filtern, numeric, NumberOfNotificationsFilteredOut, Abo |
| [Queue in anderem Konto bekommt Nachrichten](sns/queue-in-anderem-konto-bekommt-nachrichten.md) | sns, sqs, cross-account, anderes konto, sns:Subscribe, topic policy, PendingConfirmation, AuthorizationError, abo fremdes konto |
| [SMS schicken](sns/sms-schicken.md) | sns, sms, sandbox, telefonnummer, otp, verify phone number, E.164, transactional, promotional, spend limit, create-sms-sandbox-phone-number |

## [IAM](iam/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [«AccessDenied» beheben](iam/aufgaben/accessdenied-beheben.md) | accessdenied, not authorized to perform, fehlersuche, explicit deny, implicit deny, bucket arn, objekt arn, least privilege, simulator, passrole |
| [IAM einfach erklärt](iam/einfach-erklaert.md) | iam, einfach erklärt, überblick, benutzer, gruppe, rolle, policy, welche rechte, unbekannte aufgabe |
| [Access Key austauschen](iam/access-key-austauschen.md) | access key, zugriffsschlüssel, rotieren, rotation, wechseln, deaktivieren, LimitExceeded, last used, schlüssel geleakt, create-access-key, update-access-key, delete-access-key |
| [Anmeldung mit zweitem Faktor (MFA)](iam/anmeldung-mit-zweitem-faktor-mfa.md) | mfa, multi-factor authentication, zwei-faktor, virtual mfa, authenticator app, totp, enable-mfa-device, create-virtual-mfa-device, aws:multifactorauthpresent, nur mit mfa, security credentials, IAM-Benutzer |
| [Benutzer und Gruppe erstellen](iam/benutzer-und-gruppe-erstellen.md) | iam user, benutzer, gruppe, user group, add-user-to-group, attach-group-policy, konsolenzugang, login profile, passwort, readonlyaccess, least privilege, IAM-Benutzer, Rechte |
| [Eigene Rechte schreiben und vergeben (Policy)](iam/eigene-rechte-schreiben-und-vergeben-policy.md) | customer managed policy, eigene policy, create-policy, attach-role-policy, attach-group-policy, policy version, json editor, least privilege, resource arn, inline policy, put-role-policy, IAM-Policy |
| [GitHub darf auf AWS zugreifen (OIDC)](iam/github-darf-auf-aws-zugreifen-oidc.md) | oidc, github actions, openid connect, identity provider, AssumeRoleWithWebIdentity, token.actions.githubusercontent.com, ohne access key, id-token write, sub claim, immutable subject, deployment, OIDC-Rolle |
| [In eine andere Rolle wechseln (Assume Role)](iam/in-eine-andere-rolle-wechseln-assume-role.md) | assume role, sts, switch role, rolle wechseln, trust policy, temporäre zugangsdaten, profil, source_profile, get-caller-identity, AccessDenied sts:AssumeRole, MaxSessionDuration |
| [Nur eine Region erlauben](iam/nur-eine-region-erlauben.md) | aws:RequestedRegion, region sperren, deny, NotAction, nur eu-central-1, us-east-1, explicit deny, globale dienste, region einschränken |
| [Obergrenze für Rechte setzen (Permissions Boundary)](iam/obergrenze-fuer-rechte-setzen-permissions-boundary.md) | permissions boundary, grenze, maximale rechte, delegieren, put-role-permissions-boundary, put-user-permissions-boundary, iam:PermissionsBoundary, implicit deny, no permissions boundary allows |
| [Policy auf Fehler prüfen (Access Analyzer)](iam/policy-auf-fehler-pruefen-access-analyzer.md) | access analyzer, validate-policy, policy prüfen, findings, SECURITY_WARNING, ERROR, INVALID_ACTION, PASS_ROLE_WITH_STAR_IN_RESOURCE, tippfehler in policy, zu viele rechte |
| [Rechte nach Etikett vergeben (Tags)](iam/rechte-nach-etikett-vergeben-tags.md) | abac, tags, aws:PrincipalTag, aws:ResourceTag, attribute based access control, team, nur eigene instanzen, start stop nach tag, dry-run, UnauthorizedOperation |
| [Regeln für Passwörter festlegen](iam/regeln-fuer-passwoerter-festlegen.md) | password policy, passwort-richtlinie, kennwortrichtlinie, account settings, update-account-password-policy, mindestlänge, passwortablauf, max password age, password reuse, sonderzeichen, IAM-Benutzer |
| [Server darf auf AWS zugreifen (Rolle für EC2)](iam/server-darf-auf-aws-zugreifen-rolle-fuer-ec2.md) | iam role, rolle, instance profile, instanzprofil, trust policy, assume role, ec2 rolle, ssm core, amazonssmmanagedinstancecore, associate-iam-instance-profile, unable to locate credentials, service role |
| [Testen, was ein Benutzer darf (Policy Simulator)](iam/testen-was-ein-benutzer-darf-policy-simulator.md) | policy simulator, simulate-principal-policy, simulate-custom-policy, allowed, implicitdeny, explicitdeny, rechte testen, berechtigung prüfen, least privilege, context keys, mfa, region |
| [Wer hat sich wann angemeldet? (Credential Report)](iam/wer-hat-sich-wann-angemeldet-credential-report.md) | credential report, audit, letzte nutzung, last accessed, unbenutzte benutzer, mfa fehlt, alter schlüssel, password_last_used, access_key_1_last_used_date, get-service-last-accessed-details, zu viele rechte |
| [Zugriff für ein anderes AWS-Konto (Rolle)](iam/zugriff-fuer-ein-anderes-aws-konto-rolle.md) | cross account, anderes konto, trust policy, external id, sts:ExternalId, fremdes konto, partner, assume role, bucket in anderem konto, Cross-Account |

## [Secrets Manager](secrets-manager/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Funktion liest ein Passwort](secrets-manager/aufgaben/funktion-liest-ein-passwort.md) | secret, get_secret_value, lambda, umgebungsvariable, passwort nicht im code, getsecretvalue, arn mit zufallszeichen, sechs zeichen |
| [Secrets Manager einfach erklärt](secrets-manager/einfach-erklaert.md) | secrets manager, kms, einfach erklärt, überblick, passwort speichern, verschlüsseln, welcher dienst, unbekannte aufgabe |
| [Anderes Konto darf das Passwort lesen](secrets-manager/anderes-konto-darf-das-passwort-lesen.md) | secrets manager, cross-account, resource policy, put-resource-policy, kms key policy, anderes konto, AccessDeniedException, aws/secretsmanager |
| [AWS verwaltet das Datenbank-Passwort](secrets-manager/aws-verwaltet-das-datenbank-passwort.md) | rds, masterpasswort, master user password, manage master credentials in aws secrets manager, manage-master-user-password, managed rotation, rotation rds, rotate-master-user-password, secret kms key, rds!db, rotationsplan, schedule expression, RDS-Masterpasswort |
| [Container bekommt ein Passwort (ECS)](secrets-manager/container-bekommt-ein-passwort-ecs.md) | ecs, fargate, secrets, valueFrom, execution role, task definition, umgebungsvariable, ResourceInitializationError, unable to pull secrets, json key, ECS-Task |
| [Datenbank-Passwort automatisch wechseln (Rotation)](secrets-manager/datenbank-passwort-automatisch-wechseln-rotation.md) | rotation, secret rotieren, rotation function, lambda rotation, edit rotation, automatic rotation, single user, alternating users, rotate-secret, rotation-lambda-arn, rds secret, schedule expression, rotation fehlgeschlagen, RDS-Secret |
| [Hilfe: Passwort lässt sich nicht lesen](secrets-manager/hilfe-passwort-laesst-sich-nicht-lesen.md) | secrets manager, fehlersuche, AccessDeniedException, ResourceNotFoundException, InvalidRequestException, kms decrypt, timeout, Access to KMS is not allowed, GetSecretValue |
| [Mehrere Werte in einem Secret (JSON)](secrets-manager/mehrere-werte-in-einem-secret-json.md) | secrets manager, json, key value, mehrere werte, SecretString, einzelner wert, jq, json.loads, get-random-password, zugangsdaten, Werten |
| [Passwort ändern und zum alten zurück](secrets-manager/passwort-aendern-und-zum-alten-zurueck.md) | secrets manager, version, AWSCURRENT, AWSPREVIOUS, put-secret-value, update-secret-version-stage, rollback, alter wert, zurückrollen, staging label |
| [Passwort in einer Vorlage erzeugen (CloudFormation)](secrets-manager/passwort-in-einer-vorlage-erzeugen-cloudformation.md) | cloudformation, dynamic reference, resolve:secretsmanager, GenerateSecretString, SecretTargetAttachment, passwort in vorlage, rds, MasterUserPassword |
| [Passwort in zweite Region kopieren](secrets-manager/passwort-in-zweite-region-kopieren.md) | secrets manager, replikation, replica, replicate-secret-to-regions, zweite region, disaster recovery, remove-regions-from-replication, stop-replication-to-replica, promote |
| [Passwort löschen und zurückholen](secrets-manager/passwort-loeschen-und-zurueckholen.md) | secrets manager, delete-secret, restore-secret, recovery window, scheduled for deletion, InvalidRequestException, name schon vergeben, force-delete-without-recovery, cancel deletion |
| [Passwort ohne Internet lesen (VPC Endpoint)](secrets-manager/passwort-ohne-internet-lesen-vpc-endpoint.md) | secrets manager, vpc endpoint, interface endpoint, privatelink, private dns, kein internet, timeout, privates subnetz, com.amazonaws.eu-central-1.secretsmanager, endpoint policy |
| [Passwort speichern und lesen (Secret)](secrets-manager/passwort-speichern-und-lesen-secret.md) | secrets manager, secret, geheimnis, create-secret, get-secret-value, secretstring, kms key, aws/secretsmanager, passwort speichern, api key, key/value, other type of secret |
| [Server liest ein Passwort (EC2)](secrets-manager/server-liest-ein-passwort-ec2.md) | ec2, secret lesen, instance profile, GetSecretValue, python, boto3, Unable to locate credentials, AccessDeniedException, kein passwort im code, EC2-Instanz |

## [KMS](kms/README.md)

| Seite | Stichwörter |
|---|---|
| [Eigenen Schlüssel zum Verschlüsseln erstellen (KMS)](kms/eigenen-schluessel-zum-verschluesseln-erstellen-kms.md) | kms, customer managed key, kundenverwalteter schlüssel, cmk, create-key, alias, create-alias, key rotation, schlüsselrotation, enable-key-rotation, symmetric, schedule-key-deletion, KMS-Key |
| [Wer darf den Schlüssel benutzen? (Key Policy)](kms/wer-darf-den-schluessel-benutzen-key-policy.md) | key policy, schlüsselrichtlinie, put-key-policy, get-key-policy, key users, key administrators, kms:decrypt, kms:viaservice, policy view, lockout, root, accessdenied kms, KMS-Keys |

## [Systems Manager (SSM)](ssm/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Vom PC auf die private Datenbank](ssm/aufgaben/vom-pc-auf-die-private-datenbank.md) | session manager, port forwarding, portweiterleitung, tunnel, rds, private datenbank, bastion, aws-startportforwardingsessiontoremotehost, session manager plugin |
| [Systems Manager einfach erklärt](ssm/einfach-erklaert.md) | ssm, systems manager, parameter store, einfach erklärt, überblick, server verwalten, welches werkzeug, unbekannte aufgabe |
| [Alle Server automatisch verwalten](ssm/alle-server-automatisch-verwalten.md) | default host management configuration, dhmc, ohne instance profile, fleet manager, update-service-setting, AWSSystemsManagerDefaultEC2InstanceManagementRole, imdsv2, managed instance, Instanzen |
| [Auf den Server ohne SSH (Session Manager)](ssm/auf-den-server-ohne-ssh-session-manager.md) | session manager, ssm, kein ssh, port 22 zu, start-session, managed node, ssm agent, AmazonSSMManagedInstanceCore, ping status online, vpc endpoint, ssmmessages, ec2messages, Mit, Instanz |
| [Aufzeichnen, was auf dem Server getippt wird](ssm/aufzeichnen-was-auf-dem-server-getippt-wird.md) | session logging, sitzung protokollieren, SSM-SessionManagerRunShell, preferences, audit, s3 logging, cloudwatch logging, wer hat was getippt, Session-Manager-Sitzungen |
| [Befehl auf vielen Servern ausführen (Run Command)](ssm/befehl-auf-vielen-servern-ausfuehren-run-command.md) | run command, send-command, AWS-RunShellScript, befehl ausführen, mehrere instanzen, tag, get-command-invocation, ausgabe, standardoutput, ssm, ohne ssh |
| [Eigenen Befehl als Vorlage speichern (Dokument)](ssm/eigenen-befehl-als-vorlage-speichern-dokument.md) | ssm dokument, command document, schemaVersion 2.2, aws:runShellScript, create-document, send-command, parameter, interpolationType, wiederverwendbares skript, Eigenes, Command-Dokument |
| [Einstellung immer wieder herstellen (State Manager)](ssm/einstellung-immer-wieder-herstellen-state-manager.md) | association, state manager, regelmässig ausführen, zeitplan, create-association, cron, rate, tag target, soll-zustand, AWS-RunShellScript, start-associations-once |
| [Fertigen AWS-Ablauf ausführen (Automation)](ssm/fertigen-aws-ablauf-ausfuehren-automation.md) | runbook, automation, AWS-RestartEC2Instance, start-automation-execution, AutomationAssumeRole, instanz neu starten, abläufe automatisieren |
| [Gespeicherte Werte in Vorlage und Container benutzen](ssm/gespeicherte-werte-in-vorlage-und-container-benutzen.md) | resolve:ssm, ssm-secure, dynamic reference, AWS::SSM::Parameter::Value, ecs secrets, valueFrom, umgebungsvariable, execution role, ResourceInitializationError |
| [Hilfe: Server erscheint nicht in der Liste](ssm/hilfe-server-erscheint-nicht-in-der-liste.md) | managed node, instanz fehlt, TargetNotConnected, connection lost, ssm agent offline, AmazonSSMManagedInstanceCore, ssmmessages, vpc endpoint, ssm-cli get-diagnostics, Fehlersuche, Systems, Manager |
| [Port vom Server auf den eigenen PC holen](ssm/port-vom-server-auf-den-eigenen-pc-holen.md) | port forwarding, tunnel, AWS-StartPortForwardingSession, localhost, private instanz, rdp, webserver ohne öffentliche ip, start-session, SessionManagerPlugin is not found |
| [Updates prüfen und installieren (Patch Manager)](ssm/updates-pruefen-und-installieren-patch-manager.md) | patch, update, scan, install, AWS-RunPatchBaseline, patch baseline, missing patches, reboot, NoReboot, describe-instance-patch-states, compliance, Instanzen |
| [Wartung zu festen Zeiten (Maintenance Window)](ssm/wartung-zu-festen-zeiten-maintenance-window.md) | wartungsfenster, maintenance window, zeitplan, patchen nachts, register-task, register-target, cutoff, duration, zeitzone, service role |
| [Welche Software ist wo installiert? (Inventory)](ssm/welche-software-ist-wo-installiert-inventory.md) | inventory, inventar, AWS-GatherSoftwareInventory, installierte software, version, list-inventory-entries, get-inventory, association |

## [SSM Parameter Store](ssm-parameter-store/README.md)

| Seite | Stichwörter |
|---|---|
| [Mehrere gespeicherte Werte lesen (Pfad)](ssm-parameter-store/mehrere-gespeicherte-werte-lesen-pfad.md) | parameter hierarchie, pfad, path, get-parameters-by-path, recursive, get-parameters, get-parameter-history, version, label, label-parameter-version, getparametersbypath accessdenied, Versionen, Verlauf |
| [Wert speichern und lesen (Parameter Store)](ssm-parameter-store/wert-speichern-und-lesen-parameter-store.md) | parameter store, ssm parameter, put-parameter, get-parameter, securestring, string, stringlist, with-decryption, aws/ssm, kms key-id, konfiguration speichern, systems manager |

## [CloudWatch](cloudwatch/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Mail, wenn eine Funktion Fehler hat](cloudwatch/aufgaben/mail-wenn-eine-funktion-fehler-hat.md) | alarm, lambda errors, fehler, sns, mail, metrik, summe, treat missing data, fehlende daten, insufficient data, überwachung, Lambda-Funktion |
| [CloudWatch einfach erklärt](cloudwatch/einfach-erklaert.md) | cloudwatch, einfach erklärt, überblick, welcher alarm, monitoring, unbekannte aufgabe |
| [Alarm ab einer Fehlerquote in Prozent (Metric Math)](cloudwatch/alarm-ab-einer-fehlerquote-in-prozent-metric-math.md) | metric math, expression, fehlerquote, error rate, prozent, put-metric-alarm, metrics, ReturnData, errors / invocations |
| [Alarm bei ungewöhnlichen Werten (Anomaly Detection)](cloudwatch/alarm-bei-ungewoehnlichen-werten-anomaly-detection.md) | anomaly detection, anomalie, band, ANOMALY_DETECTION_BAND, put-anomaly-detector, LessThanLowerOrGreaterThanUpperThreshold, kein fester schwellwert |
| [Alle Werte auf einer Seite (Dashboard)](cloudwatch/alle-werte-auf-einer-seite-dashboard.md) | cloudwatch, dashboard, widget, put-dashboard, dashboard body, metrik widget, text widget, alarm widget, line graph, number, übersicht, get-dashboard, CloudWatch-Dashboard |
| [Eigene Zahlen messen (Custom Metric)](cloudwatch/eigene-zahlen-messen-custom-metric.md) | cloudwatch, eigene metrik, custom metric, put-metric-data, namespace, dimension, unit, einheit, list-metrics, get-metric-statistics, boto3 put_metric_data, metriken |
| [Ein Wort in den Logs zählen (Metric Filter)](cloudwatch/ein-wort-in-den-logs-zaehlen-metric-filter.md) | metric filter, metrikfilter, logs, filter pattern, fehler zählen, ERROR, put-metric-filter, metric transformation, default value, alarm auf log, log group, put-log-events, Log-Zeilen |
| [Hängenden Server automatisch neu starten](cloudwatch/haengenden-server-automatisch-neu-starten.md) | reboot, recover, neu starten, status check, StatusCheckFailed_Instance, StatusCheckFailed_System, arn:aws:automate, alarm action, ec2 aktion, selbstheilung, Instanz |
| [In Logs suchen (Logs Insights)](cloudwatch/in-logs-suchen-logs-insights.md) | cloudwatch, logs insights, abfrage, query, fields, filter, stats, sort, limit, bin, @message, @timestamp, lambda report, fehler zählen, start-query, get-query-results |
| [Logs live mitlesen (Live Tail)](cloudwatch/logs-live-mitlesen-live-tail.md) | live tail, logs tail, follow, aws logs tail, start-live-tail, filter-log-events, echtzeit, mitlesen, fehler suchen, filter pattern |
| [Logs nach einer Zeit löschen (Retention)](cloudwatch/logs-nach-einer-zeit-loeschen-retention.md) | log group, retention, aufbewahrung, never expire, kms, verschlüsselung, associate-kms-key, put-retention-policy, key policy, logs.eu-central-1.amazonaws.com |
| [Logs nach S3 kopieren](cloudwatch/logs-nach-s3-kopieren.md) | export task, create-export-task, logs archivieren, s3 export, bucket policy, GetBucketAcl failed, PutObject call on the given bucket failed, millisekunden |
| [Mail bei zu hohem Wert (Alarm)](cloudwatch/mail-bei-zu-hohem-wert-alarm.md) | cloudwatch, alarm, put-metric-alarm, sns, benachrichtigung, threshold, schwellwert, statistic, sum, average, period, evaluation periods, cpu alarm, lambda errors, treat missing data, set-alarm-state, CloudWatch-Alarm, SNS-Benachrichtigung |
| [Metriken aus Logs erstellen (viele Beispiele)](cloudwatch/metriken-aus-logs-erstellen-viele-beispiele.md) | metrikfilter, metric filter, filtermuster, filter pattern, metrikwert, metric value, standardwert, default value, dimension, namespace, json log, summe, zählen, pro shop, beispiele, protokollgruppe |
| [Neue Log-Zeilen sofort verarbeiten (Subscription Filter)](cloudwatch/neue-log-zeilen-sofort-verarbeiten-subscription-filter.md) | subscription filter, put-subscription-filter, log verarbeiten, awslogs, base64, gzip, logs.amazonaws.com, add-permission, Could not execute the lambda function, Lambda-Funktion |
| [Nur melden, wenn zwei Alarme zutreffen (Composite Alarm)](cloudwatch/nur-melden-wenn-zwei-alarme-zutreffen-composite-alarm.md) | composite alarm, zusammengesetzter alarm, alarm rule, AND, OR, NOT, put-composite-alarm, weniger fehlalarme, actions suppressor |
| [Prüfen, ob die Webseite erreichbar ist (Canary)](cloudwatch/pruefen-ob-die-webseite-erreichbar-ist-canary.md) | canary, synthetics, webseite überwachen, heartbeat, uptime, SuccessPercent, selenium, create-canary, start-canary, erreichbarkeit |
| [Speicher und Disk eines Servers messen (Agent)](cloudwatch/speicher-und-disk-eines-servers-messen-agent.md) | cloudwatch agent, amazon-cloudwatch-agent, ec2, arbeitsspeicher, ram, memory, mem_used_percent, disk_used_percent, logdatei an cloudwatch, CWAgent, CloudWatchAgentServerPolicy, fetch-config, amazon linux 2023, Logdateien |

## [CloudTrail](cloudtrail/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Alles im Konto dauerhaft aufzeichnen](cloudtrail/aufgaben/alles-im-konto-dauerhaft-aufzeichnen.md) | cloudtrail, trail, audit, protokoll, s3, multi-region, alle regionen, log file validation, protokolldateiprüfung, management events, verwaltungsereignisse, Änderungen |
| Üben: [Wer hat das gelöscht?](cloudtrail/aufgaben/wer-hat-das-geloescht.md) | event history, ereignisverlauf, wer hat gelöscht, lookup-events, terminateinstances, deletebucket, username, source ip, 90 tage, untersuchung, Herausfinden |
| [CloudTrail einfach erklärt](cloudtrail/einfach-erklaert.md) | cloudtrail, einfach erklärt, überblick, audit, protokoll, unbekannte aufgabe |
| [Alarm, wenn jemand die Firewall ändert (Security Group)](cloudtrail/alarm-wenn-jemand-die-firewall-aendert-security-group.md) | security group, AuthorizeSecurityGroupIngress, RevokeSecurityGroupIngress, ModifySecurityGroupRules, CreateSecurityGroup, metric filter, alarm, port geöffnet |
| [Alarm, wenn sich Root anmeldet](cloudtrail/alarm-wenn-sich-root-anmeldet.md) | root login, root user, ConsoleLogin, metric filter, alarm, sicherheit, userIdentity.type, signin, sns mail, test-metric-filter, Root-Benutzer |
| [Aufzeichnung für alle Regionen (Trail)](cloudtrail/aufzeichnung-fuer-alle-regionen-trail.md) | trail, multi-region trail, create-trail, start-logging, audit, s3 bucket, is-multi-region-trail, include global service events, IsLogging, InsufficientS3BucketPolicyException |
| [Aufzeichnung herunterladen und lesen (jq)](cloudtrail/aufzeichnung-herunterladen-und-lesen-jq.md) | json.gz, zcat, jq, log datei lesen, Records, AWSLogs, s3 sync, userIdentity, sourceIPAddress, eventName, digest, Trail-Logs |
| [Aufzeichnungen an CloudWatch schicken](cloudtrail/aufzeichnungen-an-cloudwatch-schicken.md) | cloudtrail, cloudwatch logs, log group, rolle, CloudTrail_CloudWatchLogs_Role, update-trail, cloud-watch-logs-log-group-arn, InvalidCloudWatchLogsRoleArnException, logs insights |
| [Aufzeichnungen mit SQL durchsuchen (Athena)](cloudtrail/aufzeichnungen-mit-sql-durchsuchen-athena.md) | athena, sql, create external table, partition projection, cloudtrail logs, useridentity, start-query-execution, abfrage, query result location, cloudtrail lake, CloudTrail-Logs |
| [Aufzeichnungen verschlüsseln (KMS)](cloudtrail/aufzeichnungen-verschluesseln-kms.md) | sse-kms, kms key, key policy, update-trail, kms-key-id, GenerateDataKey, InsufficientEncryptionPolicyException, logs verschlüsseln, Trail-Logs |
| [Nachsehen, wer was gemacht hat (Event History)](cloudtrail/nachsehen-wer-was-gemacht-hat-event-history.md) | event history, ereignisverlauf, lookup-events, 90 tage, wer hat, username, eventname, resourcename, read only, zeitraum, csv, throttling |
| [Sofort reagieren, wenn jemand etwas macht](cloudtrail/sofort-reagieren-wenn-jemand-etwas-macht.md) | AWS API Call via CloudTrail, event pattern, eventbridge regel, detail-type, eventName, sns, input transformer, security group, FailedInvocations, Auf, API-Aufruf |
| [Ungewöhnliches melden lassen (Insights)](cloudtrail/ungewoehnliches-melden-lassen-insights.md) | insights, anomalie, ApiCallRateInsight, ApiErrorRateInsight, put-insight-selectors, ungewöhnliche aktivität, InsightNotEnabledException, CloudTrail-Insight |
| [Verweigerte Zugriffe finden (AccessDenied)](cloudtrail/verweigerte-zugriffe-finden-accessdenied.md) | access denied, AccessDenied, UnauthorizedOperation, errorCode, errorMessage, decode-authorization-message, encoded authorization failure message, fehlende berechtigung, failed authentication, Abgelehnte |
| [Vorhandenen Bucket für die Aufzeichnung nehmen](cloudtrail/vorhandenen-bucket-fuer-die-aufzeichnung-nehmen.md) | bucket policy, InsufficientS3BucketPolicyException, aws:SourceArn, bucket-owner-full-control, prefix, s3-key-prefix, bestehender bucket, policy ergänzen, Bestehenden |
| [Wer hat Funktion oder Tabelle benutzt? (Data Events)](cloudtrail/wer-hat-funktion-oder-tabelle-benutzt-data-events.md) | data events, Invoke, PutItem, GetItem, DeleteItem, put-event-selectors, advanced event selectors, AWS::Lambda::Function, AWS::DynamoDB::Table, wer hat aufgerufen |
| [Wer hat welche Datei gelesen? (S3 Data Events)](cloudtrail/wer-hat-welche-datei-gelesen-s3-data-events.md) | data events, datenereignisse, GetObject, PutObject, DeleteObject, put-event-selectors, advanced event selectors, objektzugriff, resources.ARN, wer hat datei gelöscht |
| [Wurden die Aufzeichnungen verändert?](cloudtrail/wurden-die-aufzeichnungen-veraendert.md) | log file validation, integrität, digest, validate-logs, sha-256, manipulation, hash value doesn't match, not found, enable-log-file-validation, Prüfen, Trail-Logs |

## [CloudFormation](cloudformation/README.md)

| Seite | Stichwörter |
|---|---|
| Üben: [Webserver mit einer Vorlage bauen](cloudformation/aufgaben/webserver-mit-einer-vorlage-bauen.md) | template, vorlage, yaml, stack, ec2, security group, user data, fn::base64, sub, parameter, outputs, ami ssm parameter |
| [CloudFormation einfach erklärt](cloudformation/einfach-erklaert.md) | cloudformation, einfach erklärt, überblick, infrastructure as code, vorlage lesen, unbekannte aufgabe |
| [Änderung zuerst ansehen, dann ausführen (Change Set)](cloudformation/aenderung-zuerst-ansehen-dann-ausfuehren-change-set.md) | change set, änderungssatz, create-change-set, execute-change-set, describe-change-set, stack update, aktualisieren, replacement, use-previous-template, usepreviousvalue, vorschau, update_complete |
| [Daten behalten, wenn der Stack gelöscht wird](cloudformation/daten-behalten-wenn-der-stack-geloescht-wird.md) | DeletionPolicy, UpdateReplacePolicy, Retain, Snapshot, RetainExceptOnCreate, termination protection, löschschutz, daten behalten, rds, s3, dynamodb |
| [Eine Vorlage für Test und Produktion (Conditions)](cloudformation/eine-vorlage-fuer-test-und-produktion-conditions.md) | conditions, mappings, Fn::If, Fn::FindInMap, Fn::Equals, AWS::NoValue, umgebung, test, prod, parameter, instanztyp |
| [Fertige Vorlage: Lambda mit Rolle](cloudformation/fertige-vorlage-lambda-mit-rolle.md) | lambda vorlage, AWS::Lambda::Function, AWS::IAM::Role, ZipFile, inline code, CAPABILITY_IAM, InsufficientCapabilitiesException, umgebungsvariable, log group, Lambda-Funktion |
| [Fertige Vorlage: Netz mit Subnetzen (VPC)](cloudformation/fertige-vorlage-netz-mit-subnetzen-vpc.md) | vpc vorlage, template, subnetz, internet gateway, nat gateway, route table, zwei az, Fn::GetAZs, Fn::Cidr, yaml |
| [Fertige Vorlage: S3-Bucket](cloudformation/fertige-vorlage-s3-bucket.md) | bucket vorlage, AWS::S3::Bucket, AWS::S3::BucketPolicy, https erzwingen, versioning, lifecycle, verschlüsselung, public access block, template |
| [Grosse Vorlage aufteilen (Nested Stacks)](cloudformation/grosse-vorlage-aufteilen-nested-stacks.md) | nested stack, AWS::CloudFormation::Stack, TemplateURL, package, root stack, CAPABILITY_AUTO_EXPAND, verschachtelt, modul |
| [Hat jemand etwas von Hand geändert? (Drift)](cloudformation/hat-jemand-etwas-von-hand-geaendert-drift.md) | drift, drift detection, detect-stack-drift, drifted, in_sync, modified, deleted, view drift results, describe-stack-resource-drifts, von hand geändert, abweichung, stack actions, Stacks |
| [Hilfe: Stack schlägt fehl (Rollback)](cloudformation/hilfe-stack-schlaegt-fehl-rollback.md) | ROLLBACK_COMPLETE, ROLLBACK_IN_PROGRESS, UPDATE_ROLLBACK_FAILED, CREATE_FAILED, DELETE_FAILED, Resource creation cancelled, continue-update-rollback, disable-rollback, stack failure options, InsufficientCapabilities, Fehlersuche |
| [Stack löschen, auch wenn er hängt](cloudformation/stack-loeschen-auch-wenn-er-haengt.md) | delete-stack, stack löschen, delete_failed, retain resources, force delete, deletionpolicy, retain, termination protection, bucket nicht leer, aufräumen, teardown, delete_complete |
| [Stack wartet, bis der Server läuft (cfn-init)](cloudformation/stack-wartet-bis-der-server-laeuft-cfn-init.md) | cfn-init, cfn-signal, CreationPolicy, ResourceSignal, user data, AWS::CloudFormation::Init, Failed to receive 1 resource signal(s), timeout, webserver |
| [Von Hand Erstelltes in einen Stack übernehmen (Import)](cloudformation/von-hand-erstelltes-in-einen-stack-uebernehmen-import.md) | resource import, importieren, change set type import, resources-to-import, bestehende ressource, IMPORT_COMPLETE, already exists, DeletionPolicy |
| [Vorlage hochladen und Stack erstellen](cloudformation/vorlage-hochladen-und-stack-erstellen.md) | cloudformation, cfn, stack, create-stack, template, vorlage, yaml, s3 bucket, upload a template file, deploy, rollback, create_failed, stack events, outputs, Beispiel, S3-Bucket |
| [Vorlage mit Fragen und Ergebnissen (Parameters, Outputs)](cloudformation/vorlage-mit-fragen-und-ergebnissen-parameters-outputs.md) | cloudformation template, parameters, parameter, outputs, export, importvalue, ref, getatt, sub, conditions, if, novalue, allowedvalues, aws::ec2::vpc::id, pseudo parameter, stackname |
| [Werte an einen anderen Stack geben (Export)](cloudformation/werte-an-einen-anderen-stack-geben-export.md) | export, Fn::ImportValue, outputs, cross stack reference, list-exports, list-imports, cannot be deleted as it is in use, netzwerk stack, Stacks |

# Nicht auf der Dienstliste

## [CodeBuild](codebuild/README.md)

| Seite | Stichwörter |
|---|---|
| [Bauanleitung für ein Docker-Image (buildspec)](codebuild/bauanleitung-fuer-ein-docker-image-buildspec.md) | codebuild, buildspec, buildspec.yml, docker build, docker push, ecr login, pre_build, build, post_build, artifacts, imagedefinitions.json, image tag, phasen, yaml, Docker-Build, ECS |
| [Docker-Image automatisch bauen (CodeBuild)](codebuild/docker-image-automatisch-bauen-codebuild.md) | codebuild, build projekt, create-project, privileged mode, privilegiert, docker, ecr push, service role, s3 quelle, source.zip, start-build, build log, managed image, CodeBuild-Projekt |

## [CodePipeline](codepipeline/README.md)

| Seite | Stichwörter |
|---|---|
| [Code automatisch bauen und veröffentlichen (Pipeline)](codepipeline/code-automatisch-bauen-und-veroeffentlichen-pipeline.md) | codepipeline, pipeline, ci/cd, source stage, build stage, deploy stage, s3 quelle, codebuild, ecs deploy, imagedefinitions.json, artefakt, artifact store, versioning, automatisch ausrollen |
| [Pipeline starten und Fehler finden](codepipeline/pipeline-starten-und-fehler-finden.md) | codepipeline, release change, start-pipeline-execution, pipeline fehlgeschlagen, failed, get-pipeline-state, errordetails, stage wiederholen, retry, build log, fehlersuche, troubleshooting, Hand |

## [EKS](eks/README.md)

| Seite | Stichwörter |
|---|---|
| [Anwendung auf Kubernetes starten](eks/anwendung-auf-kubernetes-starten.md) | eks, kubernetes, kubectl, deployment, service, clusterip, replicas, pod, manifest, yaml, kubectl apply, rollout status, namespace, ecr image, Vertiefung, Grundzüge |
| [Kubernetes starten (EKS Cluster)](eks/kubernetes-starten-eks-cluster.md) | eks, kubernetes, k8s, cluster, node group, managed node group, kubectl, update-kubeconfig, cluster role, node role, AmazonEKSClusterPolicy, AmazonEKSWorkerNodePolicy, access entry, worker nodes, EKS-Cluster, Vertiefung, Grundzüge |
| [Mehr Kopien bei hoher CPU (Kubernetes)](eks/mehr-kopien-bei-hoher-cpu-kubernetes.md) | eks, kubernetes, hpa, horizontal pod autoscaler, autoscaling, pods skalieren, cpu, metrics server, kubectl autoscale, kubectl get hpa, averageutilization, replicas, last erzeugen, Vertiefung, Grundzüge |
