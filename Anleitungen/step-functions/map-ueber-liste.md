[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Jeden Eintrag einer Liste verarbeiten mit Map

**Dienst:** Step Functions · **Stichwörter:** step functions, map, inline map, liste, array, schleife, for each, items, itemprocessor, itemselector, maxconcurrency, iteration

## Ziel
State Machine `positionen-ablauf` rechnet für jede Position einer Bestellung den Betrag und bildet die Summe.

## Voraussetzungen
Keine.

## Schritte in der Konsole
1. **Step Functions → State machines → Create state machine → Create from blank**.
2. Name `positionen-ablauf`, Typ **Standard** → **Continue**.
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
aws iam create-role --role-name positionen-ablauf-rolle --assume-role-policy-document file://trust.json

# 2. Ablauf
cat > ablauf.json <<'EOF'
{
  "QueryLanguage": "JSONata",
  "StartAt": "JedePosition",
  "States": {
    "JedePosition": {
      "Type": "Map",
      "Items": "{% $states.input.positionen %}",
      "MaxConcurrency": 5,
      "ItemSelector": {
        "nr": "{% $states.context.Map.Item.Index %}",
        "position": "{% $states.context.Map.Item.Value %}"
      },
      "ItemProcessor": {
        "ProcessorConfig": { "Mode": "INLINE" },
        "StartAt": "Rechnen",
        "States": {
          "Rechnen": {
            "Type": "Pass",
            "Output": {
              "artikel": "{% $states.input.position.artikel %}",
              "total": "{% $states.input.position.menge * $states.input.position.preis %}"
            },
            "End": true
          }
        }
      },
      "Output": {
        "positionen": "{% $states.result %}",
        "summe": "{% $sum($states.result.total) %}"
      },
      "End": true
    }
  }
}
EOF

# 3. State Machine
sleep 10
SM_ARN=$(aws stepfunctions create-state-machine --name positionen-ablauf \
  --definition file://ablauf.json \
  --role-arn arn:aws:iam::$KONTO:role/positionen-ablauf-rolle \
  --query stateMachineArn --output text)
```
`Rechnen` ist ein Platzhalter. Dort kommt der echte Schritt hin, z. B. [Lambda](lambda-aufrufen.md) oder [DynamoDB](dynamodb-direkt-schreiben.md).

`MaxConcurrency` 1 = der Reihe nach, höchstens 40 gleichzeitig.

## Prüfen, ob es geht
```bash
EXEC=$(aws stepfunctions start-execution --state-machine-arn $SM_ARN \
  --input '{"positionen":[{"artikel":"Stift","menge":2,"preis":10},{"artikel":"Heft","menge":3,"preis":5}]}' \
  --query executionArn --output text)
sleep 5
aws stepfunctions describe-execution --execution-arn $EXEC --query '{Status:status,Output:output}'
```
Erwartet: `SUCCEEDED`, zwei Einträge mit `total` 20 und 15, `summe` 35.

## Typische Fehler
- `Items` ergibt keine Liste → Pfad prüfen, im Input muss `[...]` stehen.
- Ein Eintrag scheitert, alles bricht ab → im `ItemProcessor` am Schritt selbst ein `Catch` setzen.
- `Retry` am `Map` wiederholt alle Einträge → `Retry` an den Schritt im `ItemProcessor` setzen.
- Sehr lange Liste scheitert → bei 25'000 Verlaufseinträgen ist Schluss, dann Distributed Map nehmen.

## Aufräumen
```bash
aws stepfunctions delete-state-machine --state-machine-arn $SM_ARN
aws iam delete-role --role-name positionen-ablauf-rolle
```

## Mehr dazu
- [AWS: Map im Modus Inline](https://docs.aws.amazon.com/step-functions/latest/dg/state-map-inline.html)
- [Verschiedene Schritte gleichzeitig: Parallel](parallel-ausfuehren.md)
