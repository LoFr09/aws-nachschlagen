[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# CloudWatch

Wofür: Metriken, Logs und Alarme.

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Mail bekommen, wenn eine Lambda-Funktion Fehler hat](aufgaben/alarm-wenn-lambda-fehler-hat.md) | alarm, lambda errors, fehler, sns, mail, metrik, summe, treat missing data, fehlende daten, insufficient data, überwachung |
| [Container-Webseite auf Fargate mit Logs in CloudWatch](../ablaeufe/container-webseite-fargate-mit-logs.md) | ecs, fargate, container, webseite, öffentliches image, httpd, task definition, aufgabendefinition, einstiegspunkt, entrypoint, befehl, command, awslogs, protokollgruppe, log group, öffentliche ip, service, ohne load balancer |
| [CPU-Alarm, der eine Mail schickt und eine Instanz dazunimmt](../ablaeufe/alarm-mit-mail-und-skalierung.md) | cloudwatch alarm, cpuutilization, autoscalinggroupname, sns, mail, email, pendingconfirmation, einfache skalierung, simple scaling, plus eine instanz, alarm testen, set-alarm-state, period 300 |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [CloudWatch-Alarm mit SNS-Benachrichtigung](alarm-mit-sns.md) | cloudwatch, alarm, put-metric-alarm, sns, benachrichtigung, threshold, schwellwert, statistic, sum, average, period, evaluation periods, cpu alarm, lambda errors, treat missing data, set-alarm-state |
| [CloudWatch Agent auf EC2 installieren (RAM, Disk, Logdateien)](cloudwatch-agent-auf-ec2.md) | cloudwatch agent, amazon-cloudwatch-agent, ec2, arbeitsspeicher, ram, memory, mem_used_percent, disk_used_percent, logdatei an cloudwatch, CWAgent, CloudWatchAgentServerPolicy, fetch-config, amazon linux 2023 |
| [CloudWatch-Dashboard anlegen](dashboard-anlegen.md) | cloudwatch, dashboard, widget, put-dashboard, dashboard body, metrik widget, text widget, alarm widget, line graph, number, übersicht, get-dashboard |
| [Eigene Metrik an CloudWatch senden (Custom Metric)](eigene-metrik-senden.md) | cloudwatch, eigene metrik, custom metric, put-metric-data, namespace, dimension, unit, einheit, list-metrics, get-metric-statistics, boto3 put_metric_data, metriken |
| [CloudWatch Logs Insights: Logs abfragen](logs-insights-abfrage.md) | cloudwatch, logs insights, abfrage, query, fields, filter, stats, sort, limit, bin, @message, @timestamp, lambda report, fehler zählen, start-query, get-query-results |
| [Metric Filter: aus Log-Zeilen eine Metrik machen](metric-filter-aus-logs.md) | metric filter, metrikfilter, logs, filter pattern, fehler zählen, ERROR, put-metric-filter, metric transformation, default value, alarm auf log, log group, put-log-events |
