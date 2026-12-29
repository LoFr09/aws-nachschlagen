[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# State Machine über API Gateway starten, ohne Lambda

**Dienst:** Step Functions, API Gateway · **Stichwörter:** step functions, api gateway, http api, rest api, startexecution, StepFunctions-StartExecution, StartSyncExecution, first-class integration, post, curl, states:StartExecution, apigateway.amazonaws.com

## Ziel
Ein Aufruf aus dem Web (`POST /bestellung`) startet den Ablauf `api-ablauf`.

**Achtung:** Diese API ist öffentlich. Nach dem Test löschen.

## Voraussetzungen
State Machine `api-ablauf`, Typ **Standard**, [angelegt wie hier](erste-state-machine-anlegen.md) mit diesem Code:
```json
{
  "QueryLanguage": "JSONata",
  "StartAt": "Merken",
  "States": {
    "Merken": { "Type": "Pass", "Output": "{% $states.input %}", "End": true }
  }
}
```

## Schritte in der Konsole
1. IAM → **Roles** → **Create role** → **AWS service** → **API Gateway** → **Next** → **Next**, Name `api-startet-ablauf-rolle` → **Create role**.
2. Rolle öffnen → **Add permissions** → **Create inline policy** → **JSON**, einfügen, Kontonummer anpassen, speichern. ARN der Rolle kopieren.
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": "states:StartExecution",
         "Resource": "arn:aws:states:eu-central-1:111122223333:stateMachine:api-ablauf"
       }
     ]
   }
   ```
3. API Gateway → **Create API** → **REST API** → **Build**, Name `bestell-api` → **Create API**.
4. **Create resource**, Name `bestellung`.
5. Auf `/bestellung` **Create method**: **POST**, **AWS service**, Region `eu-central-1`, Service **Step Functions**, HTTP method **POST**.
6. **Use action name** → `StartExecution`, Execution role = ARN aus Schritt 2 → **Create method**.
7. **Integration request** → **Edit** → **Mapping templates** (Umbau der Anfrage) → `application/json`, einfügen → **Save**.
   ```text
   {
     "input": "$util.escapeJavaScript($input.json('$'))",
     "stateMachineArn": "arn:aws:states:eu-central-1:111122223333:stateMachine:api-ablauf"
   }
   ```
8. **Deploy API** → **New stage**, Name `test` → **Deploy**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Aufrufer will das Ergebnis | [Express](express-workflow-mit-logs.md), dazu `StartSyncExecution` in Schritt 6 und in der Policy |
| HTTP API verlangt | [HTTP API](../api-gateway/http-api-mit-lambda.md) mit [diesen Werten](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-aws-services-reference.html) |

## Prüfen
Methode **POST** → Reiter **Test** → Request body `{"id": "A-100"}` → **Test**. Antwort: `executionArn`.
Von aussen: Invoke URL plus `/bestellung`.

## Typische Fehler
- `AccessDeniedException` → Rolle oder Kontonummer falsch.
- `Missing Authentication Token` → URL unvollständig.

## Aufräumen
API, State Machine und beide Rollen löschen.

## Mehr dazu
[Step Functions einfach erklärt](einfach-erklaert.md) · [AWS: Step Functions über API Gateway](https://docs.aws.amazon.com/step-functions/latest/dg/tutorial-api-gateway.html)
