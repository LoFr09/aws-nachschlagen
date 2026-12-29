[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Lambda

Wofür: Code ohne Server ausführen.

**Neu hier oder unbekannte Aufgabe? Zuerst: [Lambda einfach erklärt](einfach-erklaert.md)**

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Defekte Lambda-Funktion: S3-Dateien werden nicht aufgelistet](aufgaben/funktion-kann-bucket-nicht-lesen.md) | troubleshooting, fehlersuche, lambda, s3, listbucket, getobject, accessdenied, umgebungsvariable, bucket_name, timeout, handler, logs, statuscode 500 |
| [Lambda holt Kontakte aus einer API und macht Text daraus](aufgaben/kontakte-aus-api-formatieren.md) | lambda, python, api, urllib, json, 404, text formatieren, liste, übung code schreiben |
| [Lambda baut aus einer Bestellung eine Quittung](aufgaben/quittung-aus-bestellung-bauen.md) | lambda, python, event, liste, schleife, summe, rabatt, text formatieren, übung code schreiben, ohne api |
| [Lambda schreibt Dateien in einen privaten S3-Bucket](../ablaeufe/lambda-schreibt-in-s3.md) | lambda, python, s3, putobject, ausführungsrolle, execution role, least privilege, reports, präfix, block public access, test event, accessdenied |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [Lambda einfach erklärt](einfach-erklaert.md) | lambda, serverless, einfach erklärt, überblick, welcher trigger, welche einstellung, funktion ohne server, unbekannte aufgabe |
| [Lambda-Code ändern und neu deployen](code-aendern-und-deployen.md) | lambda, code ändern, deploy, update function code, zip, neu hochladen, timeout, memory, handler ändern, function updated, konfiguration |
| [Lambda-Code selber schreiben, ohne Vorwissen (Python-Baukasten)](code-selber-schreiben.md) | lambda, python, code schreiben, baukasten, event, return, api abfragen, urllib, urlopen, json, 404, httperror, replace, join, f-string, liste, schleife, handler, syntaxerror, text formatieren |
| [Lambda-Funktion aus einem Container-Image](container-image-als-funktion.md) | lambda, container image, docker, ecr, package-type image, ImageUri, dockerfile, public.ecr.aws/lambda/python, provenance, InvalidParameterValueException, image manifest not supported |
| [Fehlgeschlagene asynchrone Aufrufe auffangen (Destination oder DLQ)](destinations-und-dlq-bei-async.md) | lambda, destination, on failure, on success, dead-letter queue, dlq, asynchron, invocation-type event, retry, put-function-event-invoke-config, sqs:SendMessage, RetriesExhausted, DestinationDeliveryFailures |
| [Lambda bei Änderungen in einer DynamoDB-Tabelle auslösen](dynamodb-streams-trigger.md) | lambda, dynamodb streams, trigger, event source mapping, AWSLambdaDynamoDBExecutionRole, NEW_AND_OLD_IMAGES, TRIM_HORIZON, LATEST, insert, modify, remove, GetRecords, batchItemFailures |
| [Lambda über eine Function URL erreichbar machen](function-url.md) | lambda, function url, url, https, öffentlich, auth type, NONE, AWS_IAM, InvokeFunctionUrl, cors, curl, 403 forbidden, ohne api gateway |
| [Lambda-Funktion in Python mit eigener Ausführungsrolle erstellen](funktion-mit-eigener-rolle-erstellen.md) | lambda, funktion erstellen, create function, python, execution role, ausführungsrolle, trust policy, zip, deployment, handler, lambda_function, AWSLambdaBasicExecutionRole |
| [Lambda-Funktion in eine VPC hängen](lambda-in-vpc.md) | lambda, vpc, private subnetze, security group, vpc-config, AWSLambdaVPCAccessExecutionRole, eni, rds aus lambda, nat gateway, internetzugriff, vpc endpoint, timeout |
| [Python-Paket als Layer bereitstellen](layer-mit-python-paket.md) | lambda, layer, pip, requests, python paket, bibliothek, abhängigkeit, create-layer, publish-layer-version, no module named, Runtime.ImportModuleError, /opt/python |
| [Reserved und Provisioned Concurrency setzen](reserved-und-provisioned-concurrency.md) | lambda, concurrency, reserved concurrency, provisioned concurrency, throttling, TooManyRequestsException, Rate Exceeded, 429, cold start, kaltstart, gleichzeitige aufrufe, UnreservedConcurrentExecution |
| [Lambda bei S3-Upload starten (S3-Trigger)](s3-trigger.md) | lambda, s3 trigger, s3 event, upload, objectcreated, event notification, bucket notification, add-permission, resource-based policy, prefix, suffix, unquote_plus |
| [Lambda verarbeitet Nachrichten aus einer SQS-Queue (SQS-Trigger)](sqs-trigger.md) | lambda, sqs trigger, event source mapping, queue, batch size, visibility timeout, AWSLambdaSQSQueueExecutionRole, worker, nachrichten verarbeiten, ReportBatchItemFailures |
| [Lambda mit Test-Event aufrufen und Logs prüfen](test-event-und-logs-pruefen.md) | lambda, test event, testen, invoke, payload, logs, cloudwatch logs, log group, /aws/lambda, fehler finden, logs tail, accessdenied |
| [Timeout und Speicher einstellen](timeout-und-speicher-einstellen.md) | lambda, timeout, memory, speicher, memory-size, task timed out, Runtime.OutOfMemory, signal killed, max memory used, report zeile, langsam, cpu, 128 mb |
| [Umgebungsvariablen einer Lambda-Funktion setzen](umgebungsvariablen-setzen.md) | lambda, umgebungsvariablen, environment variables, env, os.environ, konfiguration, tabellenname, bucketname, update function configuration, variables |
| [Version veröffentlichen und Alias darauf zeigen lassen](versionen-und-alias.md) | lambda, version, alias, publish-version, create-alias, update-alias, $LATEST, qualifier, weighted alias, routing-config, canary, rollback, traffic aufteilen |
| [Lambda nach Zeitplan starten (EventBridge)](zeitplan-mit-eventbridge.md) | lambda, zeitplan, schedule, cron, rate, eventbridge trigger, cloudwatch events, regelmässig, täglich, alle 5 minuten, add trigger |
