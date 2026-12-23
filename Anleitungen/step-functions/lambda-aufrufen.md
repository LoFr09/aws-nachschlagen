[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda aus Step Functions aufrufen

**Dienst:** Step Functions, Lambda · **Stichwörter:** step functions, lambda invoke, task, payload, arn:aws:states:::lambda:invoke, retry, lambda:InvokeFunction, States.TaskFailed, AccessDeniedException, funktion aufrufen

## Ziel
State Machine `preis-ablauf` ruft die Funktion `preis-rechner` auf und gibt deren Ergebnis zurück.

## Voraussetzungen
Keine. Bei einer eigenen Funktion den Namen anpassen.

## Schritte in der Konsole
1. **Lambda → Create function**: Name `preis-rechner`, Runtime **Python 3.14**. Code unten einfügen → **Deploy**.
2. **Step Functions → State machines → Create state machine → Create from blank**.
3. Name `preis-ablauf`, Typ **Standard** → **Continue**.
4. Auf **Code** wechseln und den Inhalt von `ablauf.json` (unten) einfügen. `111122223333` durch deine Kontonummer ersetzen.
5. **Create** → im Dialog **Confirm**. Die Konsole legt die Rolle mit `lambda:InvokeFunction` an.
6. **Start execution** → Input aus «Prüfen» einfügen → **Start execution**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. Funktion
cat > trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "lambda.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
aws iam create-role --role-name preis-rechner-rolle --assume-role-policy-document file://trust.json
aws iam attach-role-policy --role-name preis-rechner-rolle \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
cat > lambda_function.py <<'EOF'
def lambda_handler(event, context):
    return {"total": event["menge"] * event["preis"]}
EOF
zip funktion.zip lambda_function.py
sleep 10
aws lambda create-function --function-name preis-rechner \
  --runtime python3.14 --handler lambda_function.lambda_handler \
  --role arn:aws:iam::$KONTO:role/preis-rechner-rolle \
  --zip-file fileb://funktion.zip

# 2. Rolle der State Machine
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
aws iam create-role --role-name preis-ablauf-rolle --assume-role-policy-document file://trust.json
cat > rechte.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "lambda:InvokeFunction",
      "Resource": "arn:aws:lambda:eu-central-1:111122223333:function:preis-rechner"
    }
  ]
}
EOF

# 3. Ablauf
cat > ablauf.json <<'EOF'
{
  "QueryLanguage": "JSONata",
  "StartAt": "PreisRechnen",
  "States": {
    "PreisRechnen": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Arguments": {
        "FunctionName": "arn:aws:lambda:eu-central-1:111122223333:function:preis-rechner",
        "Payload": "{% $states.input %}"
      },
      "Output": "{% $states.result.Payload %}",
      "Retry": [
        {
          "ErrorEquals": ["Lambda.ServiceException", "Lambda.SdkClientException", "Lambda.TooManyRequestsException"],
          "IntervalSeconds": 2,
          "MaxAttempts": 3,
          "BackoffRate": 2
        }
      ],
      "End": true
    }
  }
}
EOF
sed -i "s/111122223333/$KONTO/g" rechte.json ablauf.json   # echte Kontonummer einsetzen

aws iam put-role-policy --role-name preis-ablauf-rolle \
  --policy-name rechte --policy-document file://rechte.json
sleep 10
SM_ARN=$(aws stepfunctions create-state-machine --name preis-ablauf \
  --definition file://ablauf.json \
  --role-arn arn:aws:iam::$KONTO:role/preis-ablauf-rolle \
  --query stateMachineArn --output text)
```

## Prüfen, ob es geht
```bash
EXEC=$(aws stepfunctions start-execution --state-machine-arn $SM_ARN \
  --input '{"menge": 3, "preis": 20}' \
  --query executionArn --output text)
sleep 5
aws stepfunctions describe-execution --execution-arn $EXEC --query '{Status:status,Output:output}'
```
Erwartet: `SUCCEEDED` und Output `{"total":60}`.

## Typische Fehler
- `AccessDeniedException` → der Rolle fehlt `lambda:InvokeFunction` auf genau diese Funktion.
- `AccessDeniedException` bei Version oder Alias → in der Policy `:*` an den Funktions-ARN anhängen.
- Output enthält `StatusCode` und `SdkHttpMetadata` → `Output` mit `$states.result.Payload` fehlt.
- `KeyError` im Fehlertext → Feld fehlt im Input, Fehler liegt im Python-Code.

## Aufräumen
```bash
aws stepfunctions delete-state-machine --state-machine-arn $SM_ARN
aws iam delete-role-policy --role-name preis-ablauf-rolle --policy-name rechte
aws iam delete-role --role-name preis-ablauf-rolle
aws lambda delete-function --function-name preis-rechner
aws iam detach-role-policy --role-name preis-rechner-rolle \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam delete-role --role-name preis-rechner-rolle
aws logs delete-log-group --log-group-name /aws/lambda/preis-rechner
```

## Mehr dazu
- [AWS: Lambda aus Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/connect-lambda.html)
- [Fehler abfangen und wiederholen](aufgaben/fehler-abfangen-und-wiederholen.md)
- [Lambda aufrufen dürfen](../../Policy/lambda/lambda-aufrufen-duerfen.md)
