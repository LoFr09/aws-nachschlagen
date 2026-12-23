[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Express-Workflow mit CloudWatch Logs

**Dienst:** Step Functions, CloudWatch Logs · **Stichwörter:** step functions, express, standard oder express, logging, cloudwatch logs, start-sync-execution, vendedlogs, logging-configuration, log level all error fatal, logs:CreateLogDelivery, not authorized to access the Log Destination

## Ziel
Express-Workflow `schnell-ablauf` antwortet sofort mit dem Ergebnis und schreibt jeden Schritt nach CloudWatch Logs.

| | Standard | Express |
|---|---|---|
| Dauer höchstens | 1 Jahr | 5 Minuten |
| Verlauf | in Step Functions | nur in CloudWatch Logs |
| `.sync`, Task Token | ja | nein |
| Ergebnis direkt als Antwort | nein | ja |

## Voraussetzungen
Keine.

## Schritte in der Konsole
1. **Step Functions → State machines → Create state machine → Create from blank**.
2. Name `schnell-ablauf`, Typ **Express** → **Continue**.
3. Auf **Code** wechseln und den Inhalt von `ablauf.json` (unten) einfügen.
4. Auf **Config** wechseln: Log Level **ALL** wählen, **Include execution data** einschalten.
5. **Create** → **Confirm**. Die Konsole legt Rolle und Log Group an.
6. **Start execution** → Input aus «Prüfen» einfügen → **Start execution**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. Log Group
aws logs create-log-group --log-group-name /aws/vendedlogs/states/schnell-ablauf
aws logs put-retention-policy --log-group-name /aws/vendedlogs/states/schnell-ablauf --retention-in-days 7

# 2. Rolle mit Log-Rechten (Resource muss * sein)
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
aws iam create-role --role-name schnell-ablauf-rolle --assume-role-policy-document file://trust.json
cat > rechte.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogDelivery",
        "logs:CreateLogStream",
        "logs:GetLogDelivery",
        "logs:UpdateLogDelivery",
        "logs:DeleteLogDelivery",
        "logs:ListLogDeliveries",
        "logs:PutLogEvents",
        "logs:PutResourcePolicy",
        "logs:DescribeResourcePolicies",
        "logs:DescribeLogGroups"
      ],
      "Resource": "*"
    }
  ]
}
EOF
aws iam put-role-policy --role-name schnell-ablauf-rolle \
  --policy-name rechte --policy-document file://rechte.json

# 3. Ablauf und Logging
cat > ablauf.json <<'EOF'
{
  "QueryLanguage": "JSONata",
  "StartAt": "Rechnen",
  "States": {
    "Rechnen": {
      "Type": "Pass",
      "Output": { "total": "{% $states.input.menge * $states.input.preis %}" },
      "End": true
    }
  }
}
EOF
cat > logging.json <<'EOF'
{
  "level": "ALL",
  "includeExecutionData": true,
  "destinations": [
    {
      "cloudWatchLogsLogGroup": {
        "logGroupArn": "arn:aws:logs:eu-central-1:111122223333:log-group:/aws/vendedlogs/states/schnell-ablauf:*"
      }
    }
  ]
}
EOF
sed -i "s/111122223333/$KONTO/g" logging.json   # echte Kontonummer einsetzen

sleep 10
SM_ARN=$(aws stepfunctions create-state-machine --name schnell-ablauf \
  --definition file://ablauf.json --type EXPRESS \
  --logging-configuration file://logging.json \
  --role-arn arn:aws:iam::$KONTO:role/schnell-ablauf-rolle \
  --query stateMachineArn --output text)
```

## Prüfen, ob es geht
```bash
aws stepfunctions start-sync-execution --state-machine-arn $SM_ARN \
  --input '{"menge": 3, "preis": 20}' --query '{Status:status,Output:output}'
sleep 20
aws logs tail /aws/vendedlogs/states/schnell-ablauf --since 5m
```
Erwartet: `SUCCEEDED` und `{"total":60}`, im Log `ExecutionStarted` bis `ExecutionSucceeded`.

## Typische Fehler
- «not authorized to access the Log Destination» → Log-Rechte fehlen, `Resource` ist nicht `*`, oder die Rolle ist erst Sekunden alt.
- Log-ARN abgelehnt → muss mit `:*` enden.
- `list-executions` geht nicht → bei Express nur Logs, kein Verlauf.
- Schritt läuft doppelt → Express kann bei `start-execution` mehrmals laufen, Schritte wiederholbar bauen.
- Daten im Log sichtbar, die nicht dorthin gehören → `includeExecutionData` auf `false`.

## Aufräumen
```bash
aws stepfunctions delete-state-machine --state-machine-arn $SM_ARN
aws iam delete-role-policy --role-name schnell-ablauf-rolle --policy-name rechte
aws iam delete-role --role-name schnell-ablauf-rolle
aws logs delete-log-group --log-group-name /aws/vendedlogs/states/schnell-ablauf
```

## Mehr dazu
- [AWS: Logs von Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/cw-logs.html)
- [AWS: Standard oder Express](https://docs.aws.amazon.com/step-functions/latest/dg/choosing-workflow-type.html)
- [Über API Gateway starten](start-ueber-api-gateway.md)
