[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Logs sofort an eine Lambda-Funktion schicken (Subscription Filter)

**Dienst:** CloudWatch Logs, Lambda, IAM · **Stichwörter:** subscription filter, put-subscription-filter, log verarbeiten, awslogs, base64, gzip, logs.amazonaws.com, add-permission, Could not execute the lambda function

## Ziel
Jede Zeile mit `ERROR` in der Log Group `/firma/app` landet sofort in der Funktion `fehler-melder`.

## Voraussetzungen
Rechte für Lambda, IAM und CloudWatch Logs.

## Schritte in der Konsole
1. Lambda → **Create function** → Name `fehler-melder`, Runtime Python → **Create function**.
2. Reiter **Code** → Code unten einfügen → **Deploy**.
3. CloudWatch → **Log groups** → **Create log group** → Name `/firma/app` → **Create** (falls sie fehlt).
4. `/firma/app` öffnen → **Actions** → **Subscription filters** → **Create Lambda subscription filter**.
5. **Lambda function:** `fehler-melder`.
6. **Log format:** `Other`, **Subscription filter pattern** `ERROR`, Name `fehler-an-lambda`.
7. **Start streaming**. Die Berechtigung an der Funktion setzt die Konsole selbst.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
LOG_GROUP=/firma/app
FUNKTION=fehler-melder
ROLLE=fehler-melder-rolle

# 1. Rolle für die Funktion
cat > trust-lambda.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{ "Effect": "Allow", "Principal": { "Service": "lambda.amazonaws.com" }, "Action": "sts:AssumeRole" }]
}
EOF
aws iam create-role --role-name $ROLLE --assume-role-policy-document file://trust-lambda.json
aws iam attach-role-policy --role-name $ROLLE \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
sleep 10

# 2. Funktion: Paket auspacken und Zeilen ausgeben
cat > lambda_function.py <<'EOF'
import base64
import gzip
import json


def lambda_handler(event, context):
    roh = base64.b64decode(event["awslogs"]["data"])
    paket = json.loads(gzip.decompress(roh))
    if paket["messageType"] != "DATA_MESSAGE":
        return
    for eintrag in paket["logEvents"]:
        print("GEFUNDEN", paket["logGroup"], eintrag["message"])
EOF
zip -q funktion.zip lambda_function.py
aws lambda create-function --function-name $FUNKTION \
  --runtime python3.14 --handler lambda_function.lambda_handler \
  --role arn:aws:iam::$KONTO:role/$ROLLE --zip-file fileb://funktion.zip
aws lambda wait function-active-v2 --function-name $FUNKTION

# 3. Log Group (Fehler «already exists» ist in Ordnung) und Erlaubnis zum Aufrufen
aws logs create-log-group --log-group-name $LOG_GROUP
aws lambda add-permission --function-name $FUNKTION \
  --statement-id logs-darf-aufrufen --action lambda:InvokeFunction \
  --principal logs.amazonaws.com --source-account $KONTO \
  --source-arn "arn:aws:logs:$AWS_REGION:$KONTO:log-group:$LOG_GROUP:*"

# 4. Subscription Filter. Leeres Muster '' schickt alle Zeilen.
aws logs put-subscription-filter --log-group-name $LOG_GROUP \
  --filter-name fehler-an-lambda --filter-pattern ERROR \
  --destination-arn arn:aws:lambda:$AWS_REGION:$KONTO:function:$FUNKTION
```

## Prüfen, ob es geht
```bash
aws logs create-log-stream --log-group-name $LOG_GROUP --log-stream-name test
aws logs put-log-events --log-group-name $LOG_GROUP --log-stream-name test \
  --log-events "timestamp=$(date +%s000),message=ERROR Datenbank weg"
sleep 20
aws logs tail /aws/lambda/$FUNKTION --since 5m --filter-pattern GEFUNDEN
```
Erwartet: `GEFUNDEN /firma/app ERROR Datenbank weg`.

## Typische Fehler
- `Could not execute the lambda function` → `add-permission` fehlt oder `:*` am Ende der ARN fehlt.
- Funktion läuft endlos → nie die **eigene** Log Group der Funktion abonnieren.
- Funktion bekommt nur Zeichensalat → Daten sind base64 und gzip, siehe Code.
- Nichts kommt an → Muster beachtet Gross- und Kleinschreibung, `error` ist nicht `ERROR`.
- `LimitExceededException` → schon zu viele Filter auf der Log Group. Einen alten löschen.

## Aufräumen
```bash
aws logs delete-subscription-filter --log-group-name $LOG_GROUP --filter-name fehler-an-lambda
aws lambda delete-function --function-name $FUNKTION
aws logs delete-log-group --log-group-name /aws/lambda/$FUNKTION
aws logs delete-log-group --log-group-name $LOG_GROUP   # nur, wenn hier angelegt
aws iam detach-role-policy --role-name $ROLLE \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam delete-role --role-name $ROLLE
```

## Mehr dazu
- AWS: [Subscription Filters](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/SubscriptionFilters.html)
- [Metric Filter aus Logs](metric-filter-aus-logs.md) (wenn nur gezählt werden soll)
- [Policy: Lambda-Logs](../../Policy/lambda/lambda-logs.md)
