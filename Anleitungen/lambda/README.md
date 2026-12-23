[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Lambda

Wofür: Code ohne Server ausführen.

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Defekte Lambda-Funktion: S3-Dateien werden nicht aufgelistet](aufgaben/funktion-kann-bucket-nicht-lesen.md) | troubleshooting, fehlersuche, lambda, s3, listbucket, getobject, accessdenied, umgebungsvariable, bucket_name, timeout, handler, logs, statuscode 500 |
| [Lambda schreibt Dateien in einen privaten S3-Bucket](../ablaeufe/lambda-schreibt-in-s3.md) | lambda, python, s3, putobject, ausführungsrolle, execution role, least privilege, reports, präfix, block public access, test event, accessdenied |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [Lambda-Code ändern und neu deployen](code-aendern-und-deployen.md) | lambda, code ändern, deploy, update function code, zip, neu hochladen, timeout, memory, handler ändern, function updated, konfiguration |
| [Lambda über eine Function URL erreichbar machen](function-url.md) | lambda, function url, url, https, öffentlich, auth type, NONE, AWS_IAM, InvokeFunctionUrl, cors, curl, 403 forbidden, ohne api gateway |
| [Lambda-Funktion in Python mit eigener Ausführungsrolle erstellen](funktion-mit-eigener-rolle-erstellen.md) | lambda, funktion erstellen, create function, python, execution role, ausführungsrolle, trust policy, zip, deployment, handler, lambda_function, AWSLambdaBasicExecutionRole |
| [Lambda-Funktion in eine VPC hängen](lambda-in-vpc.md) | lambda, vpc, private subnetze, security group, vpc-config, AWSLambdaVPCAccessExecutionRole, eni, rds aus lambda, nat gateway, internetzugriff, vpc endpoint, timeout |
| [Lambda bei S3-Upload starten (S3-Trigger)](s3-trigger.md) | lambda, s3 trigger, s3 event, upload, objectcreated, event notification, bucket notification, add-permission, resource-based policy, prefix, suffix, unquote_plus |
| [Lambda verarbeitet Nachrichten aus einer SQS-Queue (SQS-Trigger)](sqs-trigger.md) | lambda, sqs trigger, event source mapping, queue, batch size, visibility timeout, AWSLambdaSQSQueueExecutionRole, worker, nachrichten verarbeiten, ReportBatchItemFailures |
| [Lambda mit Test-Event aufrufen und Logs prüfen](test-event-und-logs-pruefen.md) | lambda, test event, testen, invoke, payload, logs, cloudwatch logs, log group, /aws/lambda, fehler finden, logs tail, accessdenied |
| [Umgebungsvariablen einer Lambda-Funktion setzen](umgebungsvariablen-setzen.md) | lambda, umgebungsvariablen, environment variables, env, os.environ, konfiguration, tabellenname, bucketname, update function configuration, variables |
| [Lambda nach Zeitplan starten (EventBridge)](zeitplan-mit-eventbridge.md) | lambda, zeitplan, schedule, cron, rate, eventbridge trigger, cloudwatch events, regelmässig, täglich, alle 5 minuten, add trigger |
