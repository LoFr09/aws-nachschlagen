[Startseite](../../README.md) · [API Gateway](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Access Logs einschalten

**Dienst:** API Gateway, CloudWatch Logs · **Stichwörter:** access log, logging, cloudwatch logs, log group, $context, integrationErrorMessage, cloudwatchRoleArn, CloudWatch Logs role ARN must be set, execution logging, wer hat aufgerufen

## Ziel
Jeder Aufruf der API steht als Zeile in CloudWatch (Protokolle von AWS).

## Voraussetzungen
[HTTP API](http-api-mit-lambda.md) oder [REST API](rest-api-mit-methoden-und-stage.md)

## Schritte in der Konsole
**Zuerst**
1. CloudWatch → **Log groups** → **Create log group** → `/apigw/bestellungen` → **Create**.
2. ARN kopieren, ohne `:*` am Ende.

**HTTP API**
1. API → **Monitor** → **Logging** → `$default` → **Select** → **Edit**.
2. **Access logging** an, ARN und dieses Format einfügen → **Save**:
```json
{"zeit":"$context.requestTime","ip":"$context.identity.sourceIp","route":"$context.routeKey","status":"$context.status","fehler":"$context.integrationErrorMessage","authorizer":"$context.authorizer.error","id":"$context.requestId"}
```

**REST API**
1. API Gateway → **Settings**. Steht bei CloudWatch log role eine ARN? Weiter mit 4.
2. IAM → **Roles** → **Create role** → **AWS service** → **API Gateway** → zweimal **Next** → `apigw-logs-rolle` → **Create role**. ARN kopieren.
3. API Gateway → **Settings** → **Edit** → ARN einfügen → **Save changes**.
4. API → **Stages** → `prod` → **Logs and tracing** → **Edit**.
5. **Custom access logging** an, ARN der Log Group und dieses Format → **Save changes**:
```json
{"zeit":"$context.requestTime","ip":"$context.identity.sourceIp","methode":"$context.httpMethod","pfad":"$context.resourcePath","status":"$context.status","fehler":"$context.error.message","id":"$context.requestId"}
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| 14 Tage aufbewahren | Spalte **Retention** anklicken |
| Alarm bei Fehlern | [Metric Filter](../cloudwatch/metric-filter-aus-logs.md) |

## Prüfen
API aufrufen, warten, Log Group öffnen: Zeile mit `"status":"200"`.

## Typische Fehler
- `CloudWatch Logs role ARN must be set` → REST Schritte 1 bis 3.
- Format abgelehnt → `$context.requestId` muss drin sein.

## Aufräumen
Logging ausschalten, Log Group löschen (kostet nach Menge). Die Rolle gilt für **alle** REST APIs der Region. Nur löschen, wenn sie neu ist.

## Mehr dazu
[API Gateway einfach erklärt](einfach-erklaert.md) · [Fehlersuche](fehlersuche-403-500-502.md) · [AWS: HTTP API](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-logging.html) · [AWS: REST API](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-access-logging.html)
