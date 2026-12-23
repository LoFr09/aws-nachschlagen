[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda-Funktion in Python mit eigener Ausführungsrolle erstellen

**Dienst:** Lambda · **Stichwörter:** lambda, funktion erstellen, create function, python, execution role, ausführungsrolle, trust policy, zip, deployment, handler, lambda_function, AWSLambdaBasicExecutionRole

## Ziel
Eine Python-Funktion `report-schreiber` anlegen, die mit einer selbst erstellten Rolle läuft und in CloudWatch Logs schreibt.

## Voraussetzungen
Nichts. Für die Rolle brauchst du IAM-Rechte. Wenn die Funktion später auf S3, DynamoDB oder SQS zugreift, kommen die Rechte dafür zusätzlich in die Rolle (siehe «Passende Policys»).

## Schritte in der Konsole
Zuerst die Rolle, dann die Funktion. So hängt am Schluss die richtige Rolle an der Funktion.

1. IAM → Roles → **Create role**.
2. Trusted entity type **AWS service**, Use case **Lambda** → Next.
3. Policy `AWSLambdaBasicExecutionRole` anhaken (Logs schreiben). Weitere Policys je nach Aufgabe → Next.
4. Role name `report-schreiber-rolle` → **Create role**.
5. Lambda → **Create function** → **Author from scratch**.
6. Function name `report-schreiber`, Runtime **Python 3.12** (oder was die Aufgabe verlangt), Architecture **x86_64**.
7. **Change default execution role** aufklappen → **Use an existing role** → `report-schreiber-rolle`.
8. **Create function**.
9. Im Tab **Code** den Code einfügen und auf **Deploy** klicken. Ohne Deploy läuft weiter der alte Code.

## Schritte mit der CLI
```bash
REGION=eu-central-1
FUNKTION=report-schreiber
ROLLE=report-schreiber-rolle

# 1. Trust Policy: Lambda darf die Rolle übernehmen
cat > vertrauen-lambda.json <<'EOF'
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
python3 -m json.tool vertrauen-lambda.json > /dev/null && echo "JSON ok"

# 2. Rolle anlegen und ARN merken
ROLLE_ARN=$(aws iam create-role \
  --role-name $ROLLE \
  --assume-role-policy-document file://vertrauen-lambda.json \
  --query Role.Arn --output text)
echo $ROLLE_ARN

# 3. Log-Rechte anhängen
aws iam attach-role-policy \
  --role-name $ROLLE \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole

# 4. Code schreiben und prüfen
cat > lambda_function.py <<'EOF'
import json
import os


def lambda_handler(event, context):
    print("Event erhalten:", json.dumps(event))
    return {
        "statusCode": 200,
        "body": json.dumps({"nachricht": "ok", "funktion": context.function_name}),
    }
EOF
python3 -m py_compile lambda_function.py && echo "Python ok"

# 5. Zip bauen: die .py-Datei muss ganz oben im Zip liegen, nicht in einem Ordner
zip funktion.zip lambda_function.py

# 6. Funktion anlegen. Handler = <Dateiname ohne .py>.<Funktionsname>
aws lambda create-function \
  --function-name $FUNKTION \
  --runtime python3.12 \
  --handler lambda_function.lambda_handler \
  --role $ROLLE_ARN \
  --zip-file fileb://funktion.zip \
  --timeout 10 \
  --memory-size 128 \
  --region $REGION

# 7. Warten, bis die Funktion bereit ist
aws lambda wait function-active-v2 --function-name $FUNKTION --region $REGION
```

## Prüfen, ob es geht
```bash
aws lambda invoke \
  --function-name report-schreiber \
  --cli-binary-format raw-in-base64-out \
  --payload '{"test": 1}' \
  antwort.json
cat antwort.json
```
Erwartet: In der Ausgabe von `invoke` steht `"StatusCode": 200` und kein Feld `FunctionError`. `antwort.json` enthält `"statusCode": 200`.

Rolle kontrollieren:
```bash
aws lambda get-function-configuration --function-name report-schreiber --query Role --output text
```
Erwartet: `arn:aws:iam::111122223333:role/report-schreiber-rolle`.

## Typische Fehler
- `The role defined for the function cannot be assumed by Lambda` direkt nach `create-role` → neue Rolle ist noch nicht überall bekannt → ein paar Sekunden warten, Befehl nochmals ausführen.
- `AccessDeniedException` in den Logs, z. B. auf `PutItem` oder `PutObject` → Konsole hat beim Erstellen eine eigene Rolle mit nur Log-Rechten angelegt, die richtige Rolle hängt nirgends → unter Configuration → Permissions die Rolle prüfen und tauschen oder die fehlende Policy an die verwendete Rolle hängen.
- `Unable to import module 'lambda_function'` → Dateiname im Zip passt nicht zum Handler oder die Datei liegt in einem Unterordner im Zip → `unzip -l funktion.zip` zeigt die Struktur.
- `Handler 'lambda_handler' missing` → Funktionsname im Code heisst anders als im Handler.
- Code geändert, aber alte Ausgabe → in der Konsole nicht auf **Deploy** geklickt.

## Aufräumen
```bash
aws lambda delete-function --function-name report-schreiber
aws iam detach-role-policy --role-name report-schreiber-rolle \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam delete-role --role-name report-schreiber-rolle
aws logs delete-log-group --log-group-name /aws/lambda/report-schreiber
```
Reihenfolge: Funktion, dann Policys von der Rolle lösen, dann Rolle, dann Log Group. Eine Rolle mit angehängten Policys lässt sich nicht löschen.

## Passende Policys
- [Vertrauen für Lambda](../../Policy/vertrauen/trust-lambda.md)
- [Lambda-Logs](../../Policy/lambda/lambda-logs.md)
- [Lambda liest S3](../../Policy/lambda/lambda-s3-lesen.md)
- [Lambda schreibt S3](../../Policy/lambda/lambda-s3-schreiben.md)
- [Lambda und DynamoDB](../../Policy/lambda/lambda-dynamodb.md)
- [Code deployen dürfen](../../Policy/lambda/lambda-code-deployen.md)
