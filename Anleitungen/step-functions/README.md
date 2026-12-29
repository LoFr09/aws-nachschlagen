[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Step Functions

Wofür: mehrere Schritte zu einem Ablauf verbinden.

**Neu hier oder unbekannte Aufgabe? Zuerst: [Step Functions einfach erklärt](einfach-erklaert.md)**

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Ablauf mit Entscheidung bauen (Step Functions)](aufgaben/ablauf-mit-entscheidung.md) | step functions, state machine, zustandsautomat, workflow, choice, task, lambda invoke, pass, succeed, fail, asl, jsonpath, bestellung prüfen |
| [Fehler abfangen und Schritt wiederholen (Retry, Catch)](aufgaben/fehler-abfangen-und-wiederholen.md) | retry, catch, wiederholen, fehlerbehandlung, states.all, backoffrate, maxattempts, intervalseconds, sns publish, benachrichtigung bei fehler |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [Step Functions einfach erklärt](einfach-erklaert.md) | step functions, einfach erklärt, überblick, state machine, ablauf, workflow, mehrere schritte, orchestrierung, standard oder express, serverless, unbekannte aufgabe |
| [Auf eine Bestätigung warten mit Task Token](auf-bestaetigung-warten-mit-task-token.md) | step functions, task token, waitForTaskToken, callback, freigabe, bestätigung, approval, send-task-success, send-task-failure, SendTaskSuccess, States.Timeout, mensch entscheidet |
| [Verzweigen mit Choice](choice-verzweigung.md) | step functions, choice, verzweigung, bedingung, condition, if else, entscheidung, default, exists, und, oder, jsonata, States.NoChoiceMatched, fail |
| [Daten zwischen Schritten: JSONata und Variablen](daten-zwischen-schritten-mit-jsonata-und-variablen.md) | step functions, jsonata, variablen, assign, output, arguments, $states.input, $states.result, $states.context, daten weitergeben, umformen, jsonpath, querylanguage, States.QueryEvaluationError |
| [DynamoDB direkt schreiben und lesen, ohne Lambda](dynamodb-direkt-schreiben.md) | step functions, dynamodb putitem, getitem, updateitem, arn:aws:states:::dynamodb:putItem, ohne lambda, ConditionalCheckFailedException, dynamodb:PutItem, attribute_not_exists, eintrag speichern |
| [ECS-Task auf Fargate starten und auf das Ende warten](ecs-task-starten-und-warten.md) | step functions, ecs runtask, runTask.sync, fargate, container job, batch, iam:PassRole, StepFunctionsGetEventsForECSTaskRule, events:PutRule, ecs:RunTask, auf task warten |
| [Erste State Machine anlegen und starten](erste-state-machine-anlegen.md) | step functions, state machine, zustandsautomat, workflow, asl, amazon states language, pass, succeed, start-execution, create-state-machine, workflow studio, standard, querylanguage, jsonata, erste schritte |
| [Express-Workflow mit CloudWatch Logs](express-workflow-mit-logs.md) | step functions, express, standard oder express, logging, cloudwatch logs, start-sync-execution, vendedlogs, logging-configuration, log level all error fatal, logs:CreateLogDelivery, not authorized to access the Log Destination |
| [Fehlersuche: Ausführung fehlgeschlagen](fehlersuche-ausfuehrung-fehlgeschlagen.md) | step functions, fehlersuche, failed, execution failed, States.TaskFailed, States.Runtime, States.Timeout, States.Permissions, AccessDeniedException, get-execution-history, redrive, ausführung fehlgeschlagen, hängt, running |
| [Lambda aus Step Functions aufrufen](lambda-aufrufen.md) | step functions, lambda invoke, task, payload, arn:aws:states:::lambda:invoke, retry, lambda:InvokeFunction, States.TaskFailed, AccessDeniedException, funktion aufrufen |
| [Jeden Eintrag einer Liste verarbeiten mit Map](map-ueber-liste.md) | step functions, map, inline map, liste, array, schleife, for each, items, itemprocessor, itemselector, maxconcurrency, iteration |
| [Schritte gleichzeitig ausführen mit Parallel](parallel-ausfuehren.md) | step functions, parallel, branches, gleichzeitig, zweige, zusammenführen, merge, catch, States.ALL, asl |
| [SNS und SQS direkt aufrufen, ohne Lambda](sns-und-sqs-direkt-aufrufen.md) | step functions, sns publish, sqs sendmessage, arn:aws:states:::sns:publish, arn:aws:states:::sqs:sendMessage, ohne lambda, direkte integration, sns:Publish, sqs:SendMessage, mail senden |
| [State Machine per Ereignis und per Zeitplan starten](start-per-eventbridge-und-zeitplan.md) | step functions, eventbridge, regel, rule, scheduler, zeitplan, cron, automatisch starten, states:StartExecution, trigger, events.amazonaws.com, scheduler.amazonaws.com |
| [State Machine über API Gateway starten, ohne Lambda](start-ueber-api-gateway.md) | step functions, api gateway, http api, rest api, startexecution, StepFunctions-StartExecution, StartSyncExecution, first-class integration, post, curl, states:StartExecution, apigateway.amazonaws.com |
| [Warten: Sekunden oder bis zu einem Zeitpunkt](wait-und-zeitpunkt.md) | step functions, wait, warten, pause, seconds, timestamp, zeitpunkt, verzögerung, delay, utc, iso 8601 |
