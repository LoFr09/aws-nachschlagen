[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Daten zwischen Schritten: JSONata und Variablen

**Dienst:** Step Functions · **Stichwörter:** step functions, jsonata, variablen, assign, output, arguments, $states.input, $states.result, $states.context, daten weitergeben, umformen, jsonpath, querylanguage, States.QueryEvaluationError

## Ziel
State Machine `daten-ablauf` merkt sich die Bestellnummer in einer Variable, rechnet die Summe und baut am Schluss die Ausgabe.

## Voraussetzungen
Keine.

## Schritte in der Konsole
1. **Step Functions → State machines → Create state machine → Create from blank**.
2. Name `daten-ablauf`, Typ **Standard** → **Continue**.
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
aws iam create-role --role-name daten-ablauf-rolle --assume-role-policy-document file://trust.json

# 2. Ablauf
cat > ablauf.json <<'EOF'
{
  "QueryLanguage": "JSONata",
  "StartAt": "Merken",
  "States": {
    "Merken": {
      "Type": "Pass",
      "Assign": {
        "bestellId": "{% $states.input.id %}",
        "kunde": "{% $states.input.kunde.name %}"
      },
      "Output": { "positionen": "{% $states.input.positionen %}" },
      "Next": "Rechnen"
    },
    "Rechnen": {
      "Type": "Pass",
      "Assign": {
        "summe": "{% $sum($states.input.positionen.(menge * preis)) %}"
      },
      "Next": "Ausgeben"
    },
    "Ausgeben": {
      "Type": "Pass",
      "Output": {
        "text": "{% $kunde & ': Bestellung ' & $bestellId %}",
        "summe": "{% $summe %}"
      },
      "End": true
    }
  }
}
EOF

# 3. State Machine
sleep 10
SM_ARN=$(aws stepfunctions create-state-machine --name daten-ablauf \
  --definition file://ablauf.json \
  --role-arn arn:aws:iam::$KONTO:role/daten-ablauf-rolle \
  --query stateMachineArn --output text)
```

| Was | Schreibweise |
|---|---|
| Eingabe des Schritts | `{% $states.input.feld %}` |
| Antwort des Dienstes (nur Task, Map, Parallel) | `{% $states.result.feld %}` |
| Name der Ausführung | `{% $states.context.Execution.Name %}` |
| An den Dienst übergeben | `"Arguments": { ... }` |
| An den nächsten Schritt geben | `"Output": { ... }` |
| Für alle späteren Schritte merken | `"Assign": { "x": ... }`, lesen mit `$x` |
| Text verbinden | `{% 'Hallo ' & $name %}` |
| Zahl zu Text, Text zu Zahl | `{% $string($x) %}`, `{% $number($x) %}` |
| Anzahl, Summe | `{% $count($liste) %}`, `{% $sum($liste.preis) %}` |
| JSON-Text einlesen | `{% $parse($states.input.body) %}` |

## Prüfen, ob es geht
```bash
EXEC=$(aws stepfunctions start-execution --state-machine-arn $SM_ARN \
  --input '{"id":"A-100","kunde":{"name":"Mia"},"positionen":[{"menge":2,"preis":10},{"menge":3,"preis":5}]}' \
  --query executionArn --output text)
sleep 5
aws stepfunctions describe-execution --execution-arn $EXEC --query '{Status:status,Output:output}'
```
Erwartet: `SUCCEEDED`, Text `Mia: Bestellung A-100`, Summe 35.

## Typische Fehler
- `States.QueryEvaluationError` → Feld gibt es nicht. Mit `$exists(...)` prüfen.
- Ausdruck erscheint als Text → es muss genau mit `{%` beginnen und mit `%}` enden, ohne Leerzeichen davor oder danach.
- Variable leer → neue Werte gelten erst im **nächsten** Schritt.
- Variable aus `Map` oder `Parallel` aussen unbekannt → mit `Output` herausgeben.
- `Parameters`, `ResultPath` oder `.$` abgelehnt → gehört zu JSONPath, hier `Arguments` und `Output` nehmen.

## Aufräumen
```bash
aws stepfunctions delete-state-machine --state-machine-arn $SM_ARN
aws iam delete-role --role-name daten-ablauf-rolle
```

## Mehr dazu
- [AWS: Variablen](https://docs.aws.amazon.com/step-functions/latest/dg/workflow-variables.html)
- [AWS: JSONata](https://docs.aws.amazon.com/step-functions/latest/dg/transforming-data.html)
- [Verzweigen mit Choice](choice-verzweigung.md)
