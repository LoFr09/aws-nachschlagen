[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# EC2 Auto Scaling

Wofür: Anzahl Server automatisch anpassen.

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
| [Auto Scaling Group mit Launch Template hinter einem ALB](asg-mit-launch-template-hinter-alb.md) | auto scaling group, asg, launch template, alb, target group, min max desired, zwei az, health check type elb, grace period, gruppenmetriken, enable-metrics-collection, selbstheilung |
| [Instance Refresh: laufende Instanzen auf neue Launch-Template-Version bringen](instance-refresh.md) | instance refresh, rolling update, neue version, launch template version, start-instance-refresh, min healthy percentage, instance warmup, skip matching, rollback, instanzen ersetzen |
| [Skalierung mit künstlicher CPU-Last testen](skalierung-mit-last-testen.md) | lasttest, cpu last, stress, yes, scale out testen, scale in, run command, scaling activities, cpuutilization, detailed monitoring, skaliert nicht |
| [Target Tracking Scaling Policy auf CPU-Auslastung](target-tracking-cpu.md) | target tracking, scaling policy, skalierungsrichtlinie, cpu, ASGAverageCPUUtilization, zielwert 50, put-scaling-policy, alarmhigh, alarmlow, scale out, scale in, cloudwatch alarm |
