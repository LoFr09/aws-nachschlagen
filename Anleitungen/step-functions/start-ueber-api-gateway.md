[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# State Machine über API Gateway starten, ohne Lambda

**Dienst:** Step Functions, API Gateway · **Stichwörter:** step functions, api gateway, http api, rest api, startexecution, StepFunctions-StartExecution, StartSyncExecution, first-class integration, post, curl, states:StartExecution, apigateway.amazonaws.com

## Ziel
`POST /bestellung` startet die State Machine `api-ablauf`. Der Body wird zum Input.

## Voraussetzungen
Keine. Die API ist hier **ohne Anmeldung öffentlich**, nach dem Test abräumen.

## Schritte in der Konsole
Als REST API. Zuerst CLI-Schritt 1 und 2 ausführen (State Machine und Rolle).
1. **API Gateway → Create API → REST API → Build**, Name `bestell-api` → **Create API**.
2. **Create resource**, Name `bestellung`.
3. Auf `/bestellung` **Create method**: **POST**, Integration type **AWS service**, Region `eu-central-1`, Service **Step Functions**, HTTP method **POST**.
4. **Use action name** → `StartExecution`. Execution role: ARN von `api-startet-ablauf-rolle` → **Save**.
5. **Integration request** → Mapping Template für `application/json`, `111122223333` ersetzen:
   ```text
   {
     "input": "$util.escapeJavaScript($input.json('$'))",
     "stateMachineArn": "arn:aws:states:eu-central-1:111122223333:stateMachine:api-ablauf"
   }
   ```
6. **Deploy API** → **New stage**, Name `test` → **Deploy**. Aufruf: Invoke URL plus `/bestellung`.

## Schritte mit der CLI
Als HTTP API.
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. State Machine
cat > trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "states.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
aws iam create-role --role-name api-ablauf-rolle --assume-role-policy-document file://trust.json
cat > ablauf.json <<'EOF'
{
  "QueryLanguage": "JSONata",
  "StartAt": "Merken",
  "States": {
    "Merken": { "Type": "Pass", "Output": "{% $states.input %}", "End": true }
  }
}
EOF
sleep 10
SM_ARN=$(aws stepfunctions create-state-machine --name api-ablauf \
  --definition file://ablauf.json \
  --role-arn arn:aws:iam::$KONTO:role/api-ablauf-rolle \
  --query stateMachineArn --output text)

# 2. Rolle für API Gateway
cat > trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "apigateway.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
aws iam create-role --role-name api-startet-ablauf-rolle --assume-role-policy-document file://trust.json
cat > rechte.json <<'EOF'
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
EOF
sed -i "s/111122223333/$KONTO/g" rechte.json   # echte Kontonummer einsetzen
aws iam put-role-policy --role-name api-startet-ablauf-rolle \
  --policy-name rechte --policy-document file://rechte.json

# 3. HTTP API mit Integration, Route und Stage
API_ID=$(aws apigatewayv2 create-api --name bestell-api --protocol-type HTTP --query ApiId --output text)
cat > parameter.json <<EOF
{
  "StateMachineArn": "$SM_ARN",
  "Input": "\$request.body"
}
EOF
INT_ID=$(aws apigatewayv2 create-integration --api-id $API_ID \
  --integration-type AWS_PROXY --integration-subtype StepFunctions-StartExecution \
  --payload-format-version 1.0 \
  --credentials-arn arn:aws:iam::$KONTO:role/api-startet-ablauf-rolle \
  --request-parameters file://parameter.json \
  --query IntegrationId --output text)
aws apigatewayv2 create-route --api-id $API_ID \
  --route-key 'POST /bestellung' --target integrations/$INT_ID
aws apigatewayv2 create-stage --api-id $API_ID --stage-name '$default' --auto-deploy
```

## Prüfen, ob es geht
```bash
curl -s -X POST -H 'Content-Type: application/json' -d '{"id": "A-100"}' \
  https://$API_ID.execute-api.eu-central-1.amazonaws.com/bestellung
sleep 3
aws stepfunctions list-executions --state-machine-arn $SM_ARN --query 'executions[].[name,status]' --output table
```
Erwartet: Antwort mit `executionArn`, danach eine Ausführung mit `SUCCEEDED`.

Soll der Aufrufer das Ergebnis bekommen: Ablauf als [Express](express-workflow-mit-logs.md) anlegen, Subtype `StepFunctions-StartSyncExecution`, Recht `states:StartSyncExecution`. Höchstens 30 Sekunden.

## Typische Fehler
- `{"message":"Not Found"}` → Route oder Methode falsch, es muss `POST /bestellung` sein.
- `AccessDeniedException` oder Status 500 → Rolle, Vertrauen `apigateway.amazonaws.com` und ARN prüfen.
- `InvalidExecutionInput` → Body ist kein gültiges JSON.
- REST API: `Missing Authentication Token` → Stage oder Pfad fehlt in der URL.

## Aufräumen
```bash
aws apigatewayv2 delete-api --api-id $API_ID
aws iam delete-role-policy --role-name api-startet-ablauf-rolle --policy-name rechte
aws iam delete-role --role-name api-startet-ablauf-rolle
aws stepfunctions delete-state-machine --state-machine-arn $SM_ARN
aws iam delete-role --role-name api-ablauf-rolle
```
Die REST API aus der Konsole: **APIs** → `bestell-api` → **Delete**.

## Mehr dazu
- [AWS: Step Functions über API Gateway](https://docs.aws.amazon.com/step-functions/latest/dg/tutorial-api-gateway.html)
- [AWS: Integrationen der HTTP API](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-aws-services-reference.html)
- [HTTP API mit Lambda](../api-gateway/http-api-mit-lambda.md)
