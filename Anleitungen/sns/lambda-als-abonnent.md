[Startseite](../../README.md) · [SNS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda startet bei jeder SNS-Nachricht

**Dienst:** SNS, Lambda · **Stichwörter:** sns, lambda, trigger, abo, subscription, protocol lambda, add-permission, lambda:InvokeFunction, sns.amazonaws.com, resource policy

## Ziel
Eine Nachricht an `bestellungen-topic` startet die Lambda `sns-leser`.

## Voraussetzungen
Keine. Das Topic muss **Standard** sein, FIFO-Topics gehen nicht direkt an Lambda.

## Schritte in der Konsole
1. SNS → **Topics** → **Create topic** → **Standard** → Name `bestellungen-topic` → **Create topic**.
2. Lambda → **Create function** → Name `sns-leser`, Runtime Python → **Create function**.
3. Code aus Schritt 2 der CLI einfügen → **Deploy**.
4. **Configuration** → **Triggers** → **Add trigger** → **SNS** → Topic wählen → **Add**.

Die Konsole setzt die Berechtigung und das Abo selbst.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1

# 1. Topic
TOPIC_ARN=$(aws sns create-topic --name bestellungen-topic --query TopicArn --output text)

# 2. Code
cat > lambda_function.py <<'EOF'
def lambda_handler(event, context):
    for record in event["Records"]:
        print("Betreff:", record["Sns"].get("Subject"))
        print("Nachricht:", record["Sns"]["Message"])
EOF
zip funktion.zip lambda_function.py

# 3. Rolle mit Log-Rechten
cat > trust-lambda.json <<'EOF'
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
ROLLE_ARN=$(aws iam create-role --role-name sns-leser-rolle \
  --assume-role-policy-document file://trust-lambda.json --query Role.Arn --output text)
aws iam attach-role-policy --role-name sns-leser-rolle \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
sleep 10

# 4. Funktion
FUNKTION_ARN=$(aws lambda create-function --function-name sns-leser \
  --runtime python3.14 --handler lambda_function.lambda_handler \
  --role "$ROLLE_ARN" --zip-file fileb://funktion.zip \
  --query FunctionArn --output text)
aws lambda wait function-active-v2 --function-name sns-leser

# 5. SNS darf die Funktion aufrufen, nur von diesem Topic
aws lambda add-permission --function-name sns-leser --statement-id sns-aufruf \
  --action lambda:InvokeFunction --principal sns.amazonaws.com --source-arn "$TOPIC_ARN"

# 6. Abo
aws sns subscribe --topic-arn "$TOPIC_ARN" --protocol lambda \
  --notification-endpoint "$FUNKTION_ARN"
```

## Prüfen, ob es geht
```bash
aws sns publish --topic-arn "$TOPIC_ARN" --subject Test --message "A-100"
sleep 15
aws logs tail /aws/lambda/sns-leser --since 5m
```
Erwartet: `Betreff: Test` und `Nachricht: A-100`.

## Typische Fehler
- Funktion startet nie → `add-permission` fehlt oder `--source-arn` zeigt auf ein anderes Topic.
- `KeyError: 'body'` → Code für SQS benutzt → bei SNS steht der Text in `record["Sns"]["Message"]`.
- Topic ist FIFO → [FIFO-Queue](fifo-topic-mit-fifo-queue.md) dazwischen setzen und Lambda an die Queue hängen.

## Aufräumen
```bash
aws sns delete-topic --topic-arn "$TOPIC_ARN"
aws lambda delete-function --function-name sns-leser
aws logs delete-log-group --log-group-name /aws/lambda/sns-leser
aws iam detach-role-policy --role-name sns-leser-rolle \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam delete-role --role-name sns-leser-rolle
rm -f lambda_function.py funktion.zip trust-lambda.json
```

## Mehr dazu
- [AWS: Lambda mit SNS](https://docs.aws.amazon.com/lambda/latest/dg/with-sns.html)
- [Dead-Letter Queue für ein Abo](dlq-fuer-ein-abo.md)
- [Policy: Lambda sendet an SNS](../../Policy/lambda/lambda-sns-senden.md)
