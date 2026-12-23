[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Erste State Machine anlegen und starten

**Dienst:** Step Functions · **Stichwörter:** step functions, state machine, zustandsautomat, workflow, asl, amazon states language, pass, succeed, start-execution, create-state-machine, workflow studio, standard, querylanguage, jsonata, erste schritte

## Ziel
State Machine `hallo-ablauf` anlegen und starten. Sie macht aus einem Namen eine Begrüssung.

## Voraussetzungen
Keine.

## Schritte in der Konsole
1. **Step Functions → State machines → Create state machine → Create from blank**.
2. Name `hallo-ablauf`, Typ **Standard** → **Continue**.
3. Auf **Code** wechseln und den Inhalt von `ablauf.json` (unten) einfügen.
4. **Create** → im Dialog **Confirm**. Die Konsole legt die Rolle an.
5. **Start execution** → Input `{"name": "Mia"}` → **Start execution**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. Rolle (dieser Ablauf ruft nichts auf, darum ohne Rechte)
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
aws iam create-role --role-name hallo-ablauf-rolle --assume-role-policy-document file://trust.json

# 2. Ablauf
cat > ablauf.json <<'EOF'
{
  "QueryLanguage": "JSONata",
  "StartAt": "Begruessen",
  "States": {
    "Begruessen": {
      "Type": "Pass",
      "Output": { "text": "{% 'Hallo ' & $states.input.name %}" },
      "Next": "Fertig"
    },
    "Fertig": { "Type": "Succeed" }
  }
}
EOF

# 3. State Machine
sleep 10
SM_ARN=$(aws stepfunctions create-state-machine --name hallo-ablauf \
  --definition file://ablauf.json \
  --role-arn arn:aws:iam::$KONTO:role/hallo-ablauf-rolle \
  --query stateMachineArn --output text)
```

Ablauf später ändern: `ablauf.json` bearbeiten, dann
```bash
aws stepfunctions update-state-machine --state-machine-arn $SM_ARN --definition file://ablauf.json
```

## Prüfen, ob es geht
```bash
EXEC=$(aws stepfunctions start-execution --state-machine-arn $SM_ARN \
  --input '{"name": "Mia"}' \
  --query executionArn --output text)
sleep 5
aws stepfunctions describe-execution --execution-arn $EXEC --query '{Status:status,Output:output}'
```
Erwartet: `SUCCEEDED` und Output `{"text":"Hallo Mia"}`. In der Konsole sind alle Schritte grün.

## Typische Fehler
- `InvalidDefinition` → JSON kaputt, oder ein `Next` zeigt auf einen Schritt, den es nicht gibt.
- Rolle kann nicht übernommen werden → im Vertrauen muss `states.amazonaws.com` stehen, sonst 10 Sekunden warten und nochmals.
- Output ist nur `Hallo ` → das Feld `name` fehlt im Input.
- Typ Standard oder Express falsch gewählt → lässt sich nicht ändern, neu anlegen.

## Aufräumen
```bash
aws stepfunctions delete-state-machine --state-machine-arn $SM_ARN
aws iam delete-role --role-name hallo-ablauf-rolle
```

## Mehr dazu
- [AWS: State Machine mit Lambda anlegen](https://docs.aws.amazon.com/step-functions/latest/dg/tutorial-creating-lambda-state-machine.html)
- [Lambda aufrufen](lambda-aufrufen.md)
- [Vertrauen für Step Functions](../../Policy/vertrauen/trust-step-functions.md)
