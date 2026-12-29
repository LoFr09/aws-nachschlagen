[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# API Gateway

Wofür: HTTP-Schnittstelle vor Lambda.

**Neu hier oder unbekannte Aufgabe? Zuerst: [API Gateway einfach erklärt](einfach-erklaert.md)**

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [API zum Speichern, Lesen und Löschen (API Gateway, Lambda, DynamoDB)](aufgaben/crud-api-mit-lambda-und-dynamodb.md) | api, crud, http api, routen, put, get, delete, items, lambda, dynamodb, serverless, routekey, internal server error |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [API Gateway einfach erklärt](einfach-erklaert.md) | api gateway, api, einfach erklärt, überblick, http api oder rest api, route, stage, welcher schutz, unbekannte aufgabe |
| [Access Logs einschalten](access-logs-einschalten.md) | access log, logging, cloudwatch logs, log group, $context, integrationErrorMessage, cloudwatchRoleArn, CloudWatch Logs role ARN must be set, execution logging, wer hat aufgerufen |
| [Anfrage mit einem Model prüfen (REST API)](anfrage-mit-model-pruefen.md) | request validation, request validator, model, json schema, 400 bad request, Invalid request body, Missing required request parameters, pflichtfeld, eingabe prüfen |
| [API Key und Usage Plan (REST API)](api-key-und-usage-plan.md) | api key, usage plan, x-api-key, quota, throttle, rate, burst, 403 forbidden, 429, Limit Exceeded, apiKeyRequired, kontingent, kunde |
| [CORS einrichten (HTTP API und REST API)](cors-einrichten.md) | cors, Access-Control-Allow-Origin, preflight, options, blocked by cors policy, Cross-Origin Request Blocked, enable cors, mock, gateway response, browser fehler |
| [API Gateway schreibt direkt in SQS](direkt-in-sqs-schreiben.md) | sqs, SQS-SendMessage, first-class integration, ohne lambda, aws service integration, integration-subtype, credentials-arn, queue, entkoppeln, MessageBody |
| [Eigene Domain für eine HTTP API](eigene-domain-mit-zertifikat.md) | custom domain name, eigene domain, api.example.com, api mapping, base path, alias record, regional, zertifikat, disable execute-api endpoint, 403, 404 |
| [Fehlersuche: API gibt 403, 500 oder 502](fehlersuche-403-500-502.md) | 403 forbidden, Missing Authentication Token, 500 internal server error, 502 bad gateway, 504 endpoint request timed out, 401, 404, 429, Malformed Lambda proxy response, add-permission |
| [HTTP API mit Lambda-Integration, Routen GET/POST und CORS](http-api-mit-lambda.md) | api gateway, http api, apigatewayv2, lambda integration, route, GET, POST, cors, $default stage, auto deploy, invoke url, payload format 2.0, routeKey, 403, 500 |
| [API mit IAM schützen (AWS_IAM, SigV4)](iam-authentifizierung.md) | iam authorization, AWS_IAM, sigv4, signieren, execute-api:Invoke, 403 forbidden, Missing Authentication Token, curl aws-sigv4, rolle darf api aufrufen |
| [JWT Authorizer mit Cognito](jwt-authorizer-mit-cognito.md) | jwt, cognito, user pool, app client, access token, bearer, issuer, audience, 401 unauthorized, www-authenticate, invalid_token, login, initiate-auth |
| [Lambda Authorizer für eine HTTP API](lambda-authorizer-http-api.md) | lambda authorizer, custom authorizer, token prüfen, isAuthorized, simple response, authorizer payload format 2.0, 401 unauthorized, 403 forbidden, 500, authorizerResultTtlInSeconds |
| [Mock-Integration: Antwort ohne Backend](mock-integration-ohne-backend.md) | mock, mock integration, ohne lambda, feste antwort, platzhalter, health check, statusCode, mapping template, put-integration-response, integration response |
| [REST API mit Ressource, Methoden GET/POST, Lambda-Proxy und Stage](rest-api-mit-methoden-und-stage.md) | api gateway, rest api, resource, ressource, method, methode, lambda proxy, AWS_PROXY, deployment, stage, prod, invoke url, 502 bad gateway, enable cors, test-invoke-method |
| [Stage-Variablen und Canary Release (REST API)](stage-variablen-und-canary.md) | stage variable, stageVariables, canary, canary release, percentTraffic, stageVariableOverrides, promote canary, schrittweise ausrollen, neue version testen, lambda alias |
| [Throttling einstellen](throttling-einstellen.md) | throttling, rate limit, burst, 429, Too Many Requests, drosseln, begrenzen, ThrottlingRateLimit, ThrottlingBurstLimit, stage, route, überlast |
