[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda-Funktion als Ziel hinter dem ALB

**Dienst:** Elastic Load Balancing · **Stichwörter:** lambda target group, target-type lambda, alb lambda, add-permission, elasticloadbalancing.amazonaws.com, 502 bad gateway, statusCode, isBase64Encoded, serverless

## Ziel
Anfragen an `/hallo` auf dem ALB `web-alb` beantwortet eine Lambda-Funktion.

## Voraussetzungen
- ALB `web-alb` mit Listener auf Port 80: [alb-mit-target-group-anlegen.md](alb-mit-target-group-anlegen.md)

**Trust Policy** (`trust-lambda.json`):
```json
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
```
**Code** (`lambda_function.py`):
```python
import json


def lambda_handler(event, context):
    return {
        "statusCode": 200,
        "isBase64Encoded": False,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps({"nachricht": "Hallo", "pfad": event["path"]}),
    }
```

## Schritte in der Konsole
1. Lambda → **Create function**: `alb-hallo`, Runtime **Python 3.14**, neue Rolle mit Grundrechten → **Create function**.
2. Code einfügen → **Deploy**.
3. EC2 → **Target Groups** → **Create target group** → **Lambda function**, Name `lambda-tg` → **Next**.
4. `alb-hallo` wählen → **Create target group**. Die Konsole gibt dem ALB das Aufrufrecht selbst.
5. **Load Balancers** → `web-alb` → `HTTP:80` anklicken → **Add rule**, Name `hallo`.
6. **Add condition** → **Path** `/hallo` → **Confirm**.
7. **Forward to target groups** → `lambda-tg`.
8. **Priority** `30` → **Next** → **Add rule**.

## Schritte mit der CLI
Zuerst die beiden Dateien von oben speichern.
```bash
# Rolle und Funktion
ROLLE_ARN=$(aws iam create-role --role-name alb-hallo-rolle \
  --assume-role-policy-document file://trust-lambda.json --query Role.Arn --output text)
aws iam attach-role-policy --role-name alb-hallo-rolle \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
sleep 10   # neue Rolle braucht einen Moment
zip funktion.zip lambda_function.py
FN_ARN=$(aws lambda create-function --function-name alb-hallo --runtime python3.14 \
  --handler lambda_function.lambda_handler --role "$ROLLE_ARN" \
  --zip-file fileb://funktion.zip --query FunctionArn --output text)
aws lambda wait function-active-v2 --function-name alb-hallo

# Target Group: ohne Port und VPC
TG_ARN=$(aws elbv2 create-target-group --name lambda-tg --target-type lambda \
  --query 'TargetGroups[0].TargetGroupArn' --output text)

# Erst das Aufrufrecht, dann registrieren
aws lambda add-permission --function-name alb-hallo --statement-id alb-aufruf \
  --action lambda:InvokeFunction --principal elasticloadbalancing.amazonaws.com \
  --source-arn "$TG_ARN"
aws elbv2 register-targets --target-group-arn "$TG_ARN" --targets Id="$FN_ARN"

# Regel
ALB_ARN=$(aws elbv2 describe-load-balancers --names web-alb \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)
LISTENER_HTTP=$(aws elbv2 describe-listeners --load-balancer-arn "$ALB_ARN" \
  --query 'Listeners[?Port==`80`].ListenerArn | [0]' --output text)
RULE_ARN=$(aws elbv2 create-rule --listener-arn "$LISTENER_HTTP" --priority 30 \
  --conditions Field=path-pattern,Values=/hallo \
  --actions Type=forward,TargetGroupArn="$TG_ARN" \
  --query 'Rules[0].RuleArn' --output text)
```

## Prüfen, ob es geht
```bash
ALB_DNS=$(aws elbv2 describe-load-balancers --names web-alb \
  --query 'LoadBalancers[0].DNSName' --output text)
curl -si "http://$ALB_DNS/hallo"
```
Erwartet: `200` und `{"nachricht": "Hallo", "pfad": "/hallo"}`.

## Typische Fehler
- 502 → `statusCode` als Zahl und `body` als Text zurückgeben, Log der Funktion prüfen.
- `register-targets` meldet `AccessDenied` → zuerst `add-permission` ausführen.
- `The role defined for the function cannot be assumed` → 10 Sekunden warten, wiederholen.
- Browser lädt eine Datei herunter → `Content-Type` in `headers` setzen.
- Zweite Funktion lässt sich nicht registrieren → zweite Target Group anlegen.

## Aufräumen
```bash
aws elbv2 delete-rule --rule-arn "$RULE_ARN"
aws elbv2 delete-target-group --target-group-arn "$TG_ARN"
aws lambda delete-function --function-name alb-hallo
aws logs delete-log-group --log-group-name /aws/lambda/alb-hallo
aws iam detach-role-policy --role-name alb-hallo-rolle \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam delete-role --role-name alb-hallo-rolle
```

## Mehr dazu
- [AWS: Lambda als Ziel](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/lambda-functions.html)
- [Lambda-Funktion mit eigener Rolle](../lambda/funktion-mit-eigener-rolle-erstellen.md)
- [Logs der Funktion prüfen](../lambda/test-event-und-logs-pruefen.md)
