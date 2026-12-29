[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# ECS (Fargate)

Wofür: Container laufen lassen.

**Neu hier oder unbekannte Aufgabe? Zuerst: [ECS (Fargate) einfach erklärt](einfach-erklaert.md)**

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Passwort sicher in einen Container geben](aufgaben/passwort-sicher-in-den-container.md) | secrets, valuefrom, secrets manager, parameter store, umgebungsvariable, execution role, getsecretvalue, resourceinitializationerror, kein klartext |
| [Container-Service mit zwei Tasks hinter einem Load Balancer](aufgaben/zwei-tasks-hinter-load-balancer.md) | fargate, service, zwei tasks, desired count 2, alb, target group ip, zwei az, hochverfügbar, whoami, health check 404 |
| [Container-Webseite auf Fargate mit Logs in CloudWatch](../ablaeufe/container-webseite-fargate-mit-logs.md) | ecs, fargate, container, webseite, öffentliches image, httpd, task definition, aufgabendefinition, einstiegspunkt, entrypoint, befehl, command, awslogs, protokollgruppe, log group, öffentliche ip, service, ohne load balancer |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [ECS einfach erklärt](einfach-erklaert.md) | ecs, fargate, container, einfach erklärt, überblick, cluster, service, task, task definition, unbekannte aufgabe |
| [Cluster und Task Definition für Fargate anlegen (Execution Role, Logs, Port Mapping)](cluster-und-task-definition-fargate.md) | ecs, fargate, cluster, task definition, taskdefinition, execution role, ecsTaskExecutionRole, awslogs, cloudwatch logs, port mapping, containerport, awsvpc, cpu, memory, register-task-definition |
| [Fehlerhaftes Deployment automatisch zurückrollen (Circuit Breaker)](deployment-circuit-breaker-rollback.md) | ecs, deployment circuit breaker, rollback, automatisch zurückrollen, rolloutState, FAILED, ROLLBACK_SUCCESSFUL, deploymentConfiguration, rolling update, kaputtes image |
| [ECS Exec: Shell in einem laufenden Fargate-Container öffnen](ecs-exec-shell-im-container.md) | ecs exec, execute-command, enable-execute-command, shell im container, ssm, session manager plugin, ssmmessages, task role, debuggen, ExecuteCommandAgent, /bin/sh |
| [EFS-Volume in einen Fargate-Task einbinden](efs-volume-einbinden.md) | ecs, fargate, efs, volume, mountpoints, efsVolumeConfiguration, mount target, nfs, port 2049, persistente daten, gemeinsamer speicher, ResourceInitializationError, failed to invoke EFS utils |
| [Einmaligen Task starten (run-task)](einmaligen-task-starten.md) | ecs, fargate, run-task, standalone task, einmaliger task, job, batch, migration, command override, overrides, exit code, tasks-stopped |
| [Service auf Fargate Spot laufen lassen](fargate-spot-verwenden.md) | ecs, fargate spot, FARGATE_SPOT, capacity provider, capacity provider strategy, base, weight, kosten sparen, SpotInterruption, Your Spot Task was interrupted, stopTimeout |
| [Fehlersuche: Tasks starten und stoppen sofort wieder](fehlersuche-tasks-stoppen-sofort.md) | ecs, fargate, task stoppt, stopped task, stoppedreason, stopcode, CannotPullContainerError, ResourceInitializationError, essential container exited, exit code, health check, unhealthy, service events, fehlersuche, troubleshooting |
| [Task nach Zeitplan starten (EventBridge Scheduler)](geplanter-task-mit-eventbridge.md) | ecs, geplanter task, scheduled task, cron, eventbridge scheduler, run-task, zeitplan, create-schedule, scheduler.amazonaws.com, iam:PassRole, zeitzone |
| [Health Check im Container einrichten](health-check-im-container.md) | ecs, health check, healthcheck, container health, HEALTHY, UNHEALTHY, UNKNOWN, CMD-SHELL, startPeriod, interval, retries, Task failed container health checks, wget, curl |
| [Neues Image in einen laufenden Service ausrollen](neues-image-ausrollen.md) | ecs, deployment, neues image, update-service, neue revision, task definition revision, rolling update, force-new-deployment, v2, rollout, image tauschen, ausrollen |
| [Service Auto Scaling auf CPU einrichten (Target Tracking)](service-auto-scaling-cpu.md) | ecs, service auto scaling, application auto scaling, target tracking, cpu, ECSServiceAverageCPUUtilization, desiredcount, min max, skalieren, register-scalable-target, put-scaling-policy |
| [Service Connect: ein Service ruft den anderen per Name auf](service-connect-zwischen-services.md) | ecs, service connect, service discovery, namespace, cloud map, clientAliases, portName, dnsName, microservices, interner aufruf, bad address, could not resolve host |
| [Service mit 2 Tasks in 2 AZ hinter einem ALB (Target Type ip)](service-hinter-alb-zwei-az.md) | ecs, fargate, service, create-service, desired count, application load balancer, alb, target group, target type ip, awsvpc, security group, assign public ip, zwei az, multi az, listener |
| [Fargate-Task im privaten Subnetz ohne NAT (VPC Endpoints)](task-im-privaten-subnetz-mit-endpoints.md) | ecs, fargate, privates subnetz, ohne internet, ohne nat, vpc endpoint, ecr.api, ecr.dkr, logs, s3 gateway endpoint, CannotPullContainerError, ResourceInitializationError, assignPublicIp DISABLED |
| [Task Role: Container darf auf AWS-Dienste zugreifen](task-role-fuer-aws-zugriff.md) | ecs, fargate, task role, taskRoleArn, execution role, AccessDenied, Unable to locate credentials, ecs-tasks.amazonaws.com, s3 aus container, iam:PassRole |
