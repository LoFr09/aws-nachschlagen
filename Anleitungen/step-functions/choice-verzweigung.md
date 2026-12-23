[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Verzweigen mit Choice

**Dienst:** Step Functions · **Stichwörter:** step functions, choice, verzweigung, bedingung, condition, if else, entscheidung, default, exists, und, oder, jsonata, States.NoChoiceMatched, fail

## Ziel
State Machine `bestell-weiche` wählt je nach Betrag, Land und Typ einen anderen Weg.

## Voraussetzungen
Keine.

## Schritte in der Konsole
1. **Step Functions → State machines → Create state machine → Create from blank**.
2. Name `bestell-weiche`, Typ **Standard** → **Continue**.
3. Auf **Code** wechseln und den Inhalt von `ablauf.json` (unten) einfügen.
4. **Create** → im Dialog **Confirm**. Die Konsole legt die Rolle an.
5. **Start execution** → Input aus «Prüfen» einfügen → **Start execution**.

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
aws iam create-role --role-name bestell-weiche-rolle --assume-role-policy-document file://trust.json

# 2. Ablauf
cat > ablauf.json <<'EOF'
{
  "QueryLanguage": "JSONata",
  "StartAt": "Entscheiden",
  "States": {
    "Entscheiden": {
      "Type": "Choice",
      "Choices": [
        {
          "Condition": "{% $not($exists($states.input.betrag)) %}",
          "Next": "BetragFehlt"
        },
        {
          "Condition": "{% $states.input.betrag >= 1000 and $states.input.land = 'CH' %}",
          "Next": "Freigabe"
        },
        {
          "Condition": "{% $states.input.typ in ['express', 'sofort'] %}",
          "Next": "Express"
        }
      ],
      "Default": "Normal"
    },
    "Freigabe": { "Type": "Pass", "Output": { "weg": "freigabe" }, "End": true },
    "Express": { "Type": "Pass", "Output": { "weg": "express" }, "End": true },
    "Normal": { "Type": "Pass", "Output": { "weg": "normal" }, "End": true },
    "BetragFehlt": { "Type": "Fail", "Error": "BetragFehlt", "Cause": "Feld betrag fehlt" }
  }
}
EOF

# 3. State Machine
sleep 10
SM_ARN=$(aws stepfunctions create-state-machine --name bestell-weiche \
  --definition file://ablauf.json \
  --role-arn arn:aws:iam::$KONTO:role/bestell-weiche-rolle \
  --query stateMachineArn --output text)
```
Die erste passende Regel von oben gilt. Statt `Pass` kommt ein echter Schritt hin, z. B. [Lambda](lambda-aufrufen.md).

| Bedingung | Ausdruck |
|---|---|
| Text gleich | `{% $states.input.land = 'CH' %}` |
| Zahl im Bereich | `{% $states.input.betrag > 10 and $states.input.betrag <= 100 %}` |
| Eins von mehreren | `{% $states.input.typ in ['a', 'b'] %}` |
| Wahr/falsch | `{% $states.input.bezahlt = true %}` |
| Feld vorhanden | `{% $exists($states.input.mail) %}` |

## Prüfen, ob es geht
```bash
for INPUT in '{"betrag":1500,"land":"CH"}' '{"betrag":50,"typ":"express"}' '{"betrag":50}' '{}'; do
  EXEC=$(aws stepfunctions start-execution --state-machine-arn $SM_ARN \
    --input "$INPUT" --query executionArn --output text)
  sleep 3
  aws stepfunctions describe-execution --execution-arn $EXEC --query '[status,output,error]' --output text
done
```
Erwartet: `freigabe`, `express`, `normal`, zuletzt `FAILED` mit `BetragFehlt`.

## Typische Fehler
- Ausführung bricht im Choice ab → keine Regel passt und `Default` fehlt.
- Immer `Default` → Zahl kommt als Text (`"1500"`) oder Gross-/Kleinschreibung stimmt nicht.
- `Condition` nicht erlaubt → `"QueryLanguage": "JSONata"` fehlt oben.
- `Choice` mit `End` oder eigenem `Next` → geht nicht, `Next` steht nur in den Regeln.

## Aufräumen
```bash
aws stepfunctions delete-state-machine --state-machine-arn $SM_ARN
aws iam delete-role --role-name bestell-weiche-rolle
```

## Mehr dazu
- [AWS: Choice](https://docs.aws.amazon.com/step-functions/latest/dg/state-choice.html)
- [Ablauf mit Entscheidung, Schreibweise JSONPath](aufgaben/ablauf-mit-entscheidung.md)
- [Daten und Variablen mit JSONata](daten-zwischen-schritten-mit-jsonata-und-variablen.md)
