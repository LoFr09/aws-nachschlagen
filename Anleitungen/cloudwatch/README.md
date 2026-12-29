[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# CloudWatch

Wofür: Metriken, Logs und Alarme.

**Neu hier oder unbekannte Aufgabe? Zuerst: [CloudWatch einfach erklärt](einfach-erklaert.md)**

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
| [CloudWatch einfach erklärt](einfach-erklaert.md) | cloudwatch, einfach erklärt, überblick, welcher alarm, monitoring, unbekannte aufgabe |
| [Alarm mit Metric Math (z. B. Fehlerquote in Prozent)](alarm-mit-metric-math.md) | metric math, expression, fehlerquote, error rate, prozent, put-metric-alarm, metrics, ReturnData, errors / invocations |
| [CloudWatch-Alarm mit SNS-Benachrichtigung](alarm-mit-sns.md) | cloudwatch, alarm, put-metric-alarm, sns, benachrichtigung, threshold, schwellwert, statistic, sum, average, period, evaluation periods, cpu alarm, lambda errors, treat missing data, set-alarm-state |
| [Alarm startet eine hängende Instanz neu](alarm-startet-instanz-neu.md) | reboot, recover, neu starten, status check, StatusCheckFailed_Instance, StatusCheckFailed_System, arn:aws:automate, alarm action, ec2 aktion, selbstheilung |
| [Alarm bei ungewöhnlichen Werten (Anomaly Detection)](anomaly-detection-alarm.md) | anomaly detection, anomalie, band, ANOMALY_DETECTION_BAND, put-anomaly-detector, LessThanLowerOrGreaterThanUpperThreshold, kein fester schwellwert |
| [CloudWatch Agent auf EC2 installieren (RAM, Disk, Logdateien)](cloudwatch-agent-auf-ec2.md) | cloudwatch agent, amazon-cloudwatch-agent, ec2, arbeitsspeicher, ram, memory, mem_used_percent, disk_used_percent, logdatei an cloudwatch, CWAgent, CloudWatchAgentServerPolicy, fetch-config, amazon linux 2023 |
| [Composite Alarm: nur melden, wenn zwei Alarme zutreffen](composite-alarm.md) | composite alarm, zusammengesetzter alarm, alarm rule, AND, OR, NOT, put-composite-alarm, weniger fehlalarme, actions suppressor |
| [CloudWatch-Dashboard anlegen](dashboard-anlegen.md) | cloudwatch, dashboard, widget, put-dashboard, dashboard body, metrik widget, text widget, alarm widget, line graph, number, übersicht, get-dashboard |
| [Eigene Metrik an CloudWatch senden (Custom Metric)](eigene-metrik-senden.md) | cloudwatch, eigene metrik, custom metric, put-metric-data, namespace, dimension, unit, einheit, list-metrics, get-metric-statistics, boto3 put_metric_data, metriken |
| [Logs live mitlesen (Live Tail)](live-tail-und-logs-mit-cli-verfolgen.md) | live tail, logs tail, follow, aws logs tail, start-live-tail, filter-log-events, echtzeit, mitlesen, fehler suchen, filter pattern |
| [Log Group mit Aufbewahrung und KMS-Key anlegen](log-group-mit-retention-und-kms.md) | log group, retention, aufbewahrung, never expire, kms, verschlüsselung, associate-kms-key, put-retention-policy, key policy, logs.eu-central-1.amazonaws.com |
| [CloudWatch Logs Insights: Logs abfragen](logs-insights-abfrage.md) | cloudwatch, logs insights, abfrage, query, fields, filter, stats, sort, limit, bin, @message, @timestamp, lambda report, fehler zählen, start-query, get-query-results |
| [Logs einmalig nach S3 exportieren](logs-nach-s3-exportieren.md) | export task, create-export-task, logs archivieren, s3 export, bucket policy, GetBucketAcl failed, PutObject call on the given bucket failed, millisekunden |
| [Metric Filter: aus Log-Zeilen eine Metrik machen](metric-filter-aus-logs.md) | metric filter, metrikfilter, logs, filter pattern, fehler zählen, ERROR, put-metric-filter, metric transformation, default value, alarm auf log, log group, put-log-events |
| [Logs sofort an eine Lambda-Funktion schicken (Subscription Filter)](subscription-filter-an-lambda.md) | subscription filter, put-subscription-filter, log verarbeiten, awslogs, base64, gzip, logs.amazonaws.com, add-permission, Could not execute the lambda function |
| [Webseite automatisch testen (Synthetics Canary)](synthetics-canary-fuer-webseite.md) | canary, synthetics, webseite überwachen, heartbeat, uptime, SuccessPercent, selenium, create-canary, start-canary, erreichbarkeit |
