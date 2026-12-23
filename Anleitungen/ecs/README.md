[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# ECS (Fargate)

Wofür: Container laufen lassen.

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
| [Cluster und Task Definition für Fargate anlegen (Execution Role, Logs, Port Mapping)](cluster-und-task-definition-fargate.md) | ecs, fargate, cluster, task definition, taskdefinition, execution role, ecsTaskExecutionRole, awslogs, cloudwatch logs, port mapping, containerport, awsvpc, cpu, memory, register-task-definition |
| [ECS Exec: Shell in einem laufenden Fargate-Container öffnen](ecs-exec-shell-im-container.md) | ecs exec, execute-command, enable-execute-command, shell im container, ssm, session manager plugin, ssmmessages, task role, debuggen, ExecuteCommandAgent, /bin/sh |
| [Fehlersuche: Tasks starten und stoppen sofort wieder](fehlersuche-tasks-stoppen-sofort.md) | ecs, fargate, task stoppt, stopped task, stoppedreason, stopcode, CannotPullContainerError, ResourceInitializationError, essential container exited, exit code, health check, unhealthy, service events, fehlersuche, troubleshooting |
| [Neues Image in einen laufenden Service ausrollen](neues-image-ausrollen.md) | ecs, deployment, neues image, update-service, neue revision, task definition revision, rolling update, force-new-deployment, v2, rollout, image tauschen, ausrollen |
| [Service Auto Scaling auf CPU einrichten (Target Tracking)](service-auto-scaling-cpu.md) | ecs, service auto scaling, application auto scaling, target tracking, cpu, ECSServiceAverageCPUUtilization, desiredcount, min max, skalieren, register-scalable-target, put-scaling-policy |
| [Service mit 2 Tasks in 2 AZ hinter einem ALB (Target Type ip)](service-hinter-alb-zwei-az.md) | ecs, fargate, service, create-service, desired count, application load balancer, alb, target group, target type ip, awsvpc, security group, assign public ip, zwei az, multi az, listener |
