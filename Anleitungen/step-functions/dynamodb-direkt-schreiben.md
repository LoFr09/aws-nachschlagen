[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# DynamoDB direkt schreiben und lesen, ohne Lambda

**Dienst:** Step Functions, DynamoDB · **Stichwörter:** step functions, dynamodb putitem, getitem, updateitem, arn:aws:states:::dynamodb:putItem, ohne lambda, ConditionalCheckFailedException, dynamodb:PutItem, attribute_not_exists, eintrag speichern

## Ziel
State Machine `speicher-ablauf` speichert eine Bestellung in der Tabelle `bestellungen` und liest sie wieder. Gibt es die ID schon, endet der Ablauf mit einem Fehler.

## Voraussetzungen
Keine.

## Schritte in der Konsole
1. **DynamoDB → Create table**: Name `bestellungen`, Partition key `id`, Typ **String** → **Create table**.
2. **Step Functions → State machines → Create state machine → Create from blank**, Name `speicher-ablauf`, Typ **Standard** → **Continue**.
3. Auf **Code** wechseln und den Inhalt von `ablauf.json` (unten) einfügen.
4. **Create** → **Confirm**. Die Konsole legt die Rolle mit den Rechten an.
5. **Start execution** → Input aus «Prüfen» einfügen → **Start execution**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. Tabelle
aws dynamodb create-table --table-name bestellungen \
  --attribute-definitions AttributeName=id,AttributeType=S \
  --key-schema AttributeName=id,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST
aws dynamodb wait table-exists --table-name bestellungen

# 2. Rolle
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
aws iam create-role --role-name speicher-ablauf-rolle --assume-role-policy-document file://trust.json
cat > rechte.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["dynamodb:PutItem", "dynamodb:GetItem"],
      "Resource": "arn:aws:dynamodb:eu-central-1:111122223333:table/bestellungen"
    }
  ]
}
EOF
sed -i "s/111122223333/$KONTO/g" rechte.json   # echte Kontonummer einsetzen
aws iam put-role-policy --role-name speicher-ablauf-rolle \
  --policy-name rechte --policy-document file://rechte.json

# 3. Ablauf
cat > ablauf.json <<'EOF'
{
  "QueryLanguage": "JSONata",
  "StartAt": "Speichern",
  "States": {
    "Speichern": {
      "Type": "Task",
      "Resource": "arn:aws:states:::dynamodb:putItem",
      "Arguments": {
        "TableName": "bestellungen",
        "Item": {
          "id": { "S": "{% $states.input.id %}" },
          "menge": { "N": "{% $string($states.input.menge) %}" },
          "status": { "S": "neu" }
        },
        "ConditionExpression": "attribute_not_exists(id)"
      },
      "Output": "{% $states.input %}",
      "Catch": [
        { "ErrorEquals": ["DynamoDB.ConditionalCheckFailedException"], "Next": "SchonDa" }
      ],
      "Next": "Lesen"
    },
    "Lesen": {
      "Type": "Task",
      "Resource": "arn:aws:states:::dynamodb:getItem",
      "Arguments": {
        "TableName": "bestellungen",
        "Key": { "id": { "S": "{% $states.input.id %}" } },
        "ConsistentRead": true
      },
      "Output": {
        "id": "{% $states.result.Item.id.S %}",
        "menge": "{% $number($states.result.Item.menge.N) %}"
      },
      "End": true
    },
    "SchonDa": { "Type": "Fail", "Error": "BestellungSchonDa" }
  }
}
EOF
sleep 10
SM_ARN=$(aws stepfunctions create-state-machine --name speicher-ablauf \
  --definition file://ablauf.json \
  --role-arn arn:aws:iam::$KONTO:role/speicher-ablauf-rolle \
  --query stateMachineArn --output text)
```

## Prüfen, ob es geht
```bash
EXEC=$(aws stepfunctions start-execution --state-machine-arn $SM_ARN \
  --input '{"id": "A-100", "menge": 2}' \
  --query executionArn --output text)
sleep 5
aws stepfunctions describe-execution --execution-arn $EXEC --query '{Status:status,Output:output}'
aws dynamodb get-item --table-name bestellungen --key '{"id": {"S": "A-100"}}'
```
Erwartet: `SUCCEEDED`, Output mit `A-100` und `2`, der Eintrag steht in der Tabelle. Derselbe Start nochmals ergibt `FAILED`.

## Typische Fehler
- `AccessDeniedException` → Recht oder Tabellen-ARN falsch. Für `updateItem` und `deleteItem` je ein Recht ergänzen.
- Typfehler bei `N` → Zahlen als Text übergeben, darum `$string(...)`.
- `ValidationException` wegen Key → Name und Typ des Partition Key müssen genau stimmen.
- `query` gibt es so nicht → `"Resource": "arn:aws:states:::aws-sdk:dynamodb:query"` nehmen, Recht `dynamodb:Query`.

## Aufräumen
```bash
aws stepfunctions delete-state-machine --state-machine-arn $SM_ARN
aws iam delete-role-policy --role-name speicher-ablauf-rolle --policy-name rechte
aws iam delete-role --role-name speicher-ablauf-rolle
aws dynamodb delete-table --table-name bestellungen
```

## Mehr dazu
- [AWS: DynamoDB aus Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/connect-ddb.html)
- [Rechte auf eine Tabelle](../../Policy/dynamodb/dynamodb-voll-eine-tabelle.md)
