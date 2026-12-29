[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# EC2 Auto Scaling

Wofür: Anzahl Server automatisch anpassen.

**Neu hier oder unbekannte Aufgabe? Zuerst: [EC2 Auto Scaling einfach erklärt](einfach-erklaert.md)**

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Zu festen Zeiten mehr Instanzen laufen lassen](aufgaben/feste-zeiten-skalieren.md) | geplante aktion, scheduled action, scheduled scaling, uhrzeit, büroöffnungszeiten, nachts herunterfahren, cron, zeitzone, kosten sparen |
| [Load Balancer mit Auto Scaling über zwei Zonen](../ablaeufe/load-balancer-mit-auto-scaling.md) | alb, load balancer, auto scaling group, asg, target group, zielgruppe, launch template, startvorlage, zwei az, health check, /health, elb health check, unhealthy, 502, 504, min max desired |
| [CPU-Alarm, der eine Mail schickt und eine Instanz dazunimmt](../ablaeufe/alarm-mit-mail-und-skalierung.md) | cloudwatch alarm, cpuutilization, autoscalinggroupname, sns, mail, email, pendingconfirmation, einfache skalierung, simple scaling, plus eine instanz, alarm testen, set-alarm-state, period 300 |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [Auto Scaling einfach erklärt](einfach-erklaert.md) | auto scaling, asg, einfach erklärt, überblick, skalieren, welche skalierung, mehr server, unbekannte aufgabe |
| [Auto Scaling Group mit Launch Template hinter einem ALB](asg-mit-launch-template-hinter-alb.md) | auto scaling group, asg, launch template, alb, target group, min max desired, zwei az, health check type elb, grace period, gruppenmetriken, enable-metrics-collection, selbstheilung |
| [Auto Scaling Group ohne Load Balancer](asg-ohne-load-balancer.md) | auto scaling group, asg, ohne load balancer, worker, selbstheilung, feste anzahl, health check ec2, create-auto-scaling-group, launch template, min max desired |
| [Mail, wenn die Auto Scaling Group Instanzen startet oder beendet](benachrichtigung-bei-skalierung.md) | benachrichtigung, notification, sns, mail, EC2_INSTANCE_LAUNCH, EC2_INSTANCE_TERMINATE, EC2_INSTANCE_LAUNCH_ERROR, activity notifications, put-notification-configuration |
| [ELB Health Check in der Auto Scaling Group einschalten](elb-health-check-einschalten.md) | health check type, elb health check, health-check-type ELB, grace period, unhealthy instanz ersetzen, webserver abgestürzt, selbstheilung |
| [Fehlersuche: Auto Scaling Group startet keine Instanzen](fehlersuche-instanzen-starten-nicht.md) | instanz startet nicht, launch failed, activity history, describe-scaling-activities, StatusMessage, insufficient capacity, security group does not exist, Client.InternalError, You are not authorized to use launch template, suspended processes |
| [Instance Refresh: laufende Instanzen auf neue Launch-Template-Version bringen](instance-refresh.md) | instance refresh, rolling update, neue version, launch template version, start-instance-refresh, min healthy percentage, instance warmup, skip matching, rollback, instanzen ersetzen |
| [Instanz vor Scale-in schützen oder auf Standby setzen](instanz-schutz-und-standby.md) | scale-in protection, instance protection, standby, enter-standby, exit-standby, wartung, instanz aus gruppe nehmen, set-instance-protection, ProtectedFromScaleIn |
| [Auto Scaling Group auf andere Launch-Template-Version stellen](launch-template-version-wechseln.md) | launch template version, $Latest, $Default, neue version, version wechseln, zurück zur alten version, rollback, update-auto-scaling-group, modify-launch-template |
| [Lifecycle Hook: Instanz erst nach fertigem Setup in Betrieb nehmen](lifecycle-hook-beim-starten.md) | lifecycle hook, EC2_INSTANCE_LAUNCHING, Pending:Wait, complete-lifecycle-action, heartbeat timeout, CONTINUE, ABANDON, user data, put-lifecycle-hook, bootstrap |
| [Auto Scaling Group mit mehreren Instanztypen und Spot](mixed-instances-mit-spot.md) | mixed instances policy, spot instanzen, on-demand, kosten sparen, OnDemandBaseCapacity, OnDemandPercentageAboveBaseCapacity, price-capacity-optimized, capacity rebalancing, AWSServiceRoleForEC2Spot |
| [Skalierung mit künstlicher CPU-Last testen](skalierung-mit-last-testen.md) | lasttest, cpu last, stress, yes, scale out testen, scale in, run command, scaling activities, cpuutilization, detailed monitoring, skaliert nicht |
| [Skalieren nach Anfragen pro Instanz (ALBRequestCountPerTarget)](skalierung-nach-anfragen-pro-ziel.md) | ALBRequestCountPerTarget, request count per target, anfragen pro ziel, target tracking, ResourceLabel, load balancer, scaling policy |
| [Worker nach Länge der SQS-Queue skalieren](skalierung-nach-queue-laenge.md) | sqs, queue länge, backlog per instance, worker skalieren, ApproximateNumberOfMessagesVisible, GroupInServiceInstances, metric math, customized metric, target tracking |
| [Step Scaling mit eigenen CloudWatch-Alarmen](step-scaling-mit-alarm.md) | step scaling, stufenweise skalieren, scaling policy, cloudwatch alarm, StepScaling, step adjustments, MetricIntervalLowerBound, execute-policy, scale out, scale in |
| [Target Tracking Scaling Policy auf CPU-Auslastung](target-tracking-cpu.md) | target tracking, scaling policy, skalierungsrichtlinie, cpu, ASGAverageCPUUtilization, zielwert 50, put-scaling-policy, alarmhigh, alarmlow, scale out, scale in, cloudwatch alarm |
| [Warm Pool: vorbereitete Instanzen für schnelles Hochskalieren](warm-pool.md) | warm pool, vorgewärmte instanzen, Warmed:Stopped, Warmed:Pending:Wait, put-warm-pool, langer start, bootzeit, lifecycle hook, reuse on scale in, hibernated |
