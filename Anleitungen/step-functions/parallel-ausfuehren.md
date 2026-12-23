[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Schritte gleichzeitig ausführen mit Parallel

**Dienst:** Step Functions · **Stichwörter:** step functions, parallel, branches, gleichzeitig, zweige, zusammenführen, merge, catch, States.ALL, asl

## Ziel
State Machine `doppel-pruefung` führt zwei Zweige gleichzeitig aus und fasst beide Ergebnisse zusammen.

## Voraussetzungen
Keine.

## Schritte in der Konsole
1. **Step Functions → State machines → Create state machine → Create from blank**.
2. Name `doppel-pruefung`, Typ **Standard** → **Continue**.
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
aws iam create-role --role-name doppel-pruefung-rolle --assume-role-policy-document file://trust.json

# 2. Ablauf
cat > ablauf.json <<'EOF'
{
  "QueryLanguage": "JSONata",
  "StartAt": "Beides",
  "States": {
    "Beides": {
      "Type": "Parallel",
      "Branches": [
        {
          "StartAt": "LagerWarten",
          "States": {
            "LagerWarten": { "Type": "Wait", "Seconds": 5, "Next": "Lager" },
            "Lager": { "Type": "Pass", "Output": { "lager": "ok" }, "End": true }
          }
        },
        {
          "StartAt": "KreditWarten",
          "States": {
            "KreditWarten": { "Type": "Wait", "Seconds": 5, "Next": "Kredit" },
            "Kredit": { "Type": "Pass", "Output": { "kredit": "ok" }, "End": true }
          }
        }
      ],
      "Output": "{% $merge($states.result) %}",
      "Catch": [
        { "ErrorEquals": ["States.ALL"], "Next": "Gescheitert" }
      ],
      "Next": "Fertig"
    },
    "Fertig": { "Type": "Succeed" },
    "Gescheitert": { "Type": "Fail", "Error": "ZweigGescheitert" }
  }
}
EOF

# 3. State Machine
sleep 10
SM_ARN=$(aws stepfunctions create-state-machine --name doppel-pruefung \
  --definition file://ablauf.json \
  --role-arn arn:aws:iam::$KONTO:role/doppel-pruefung-rolle \
  --query stateMachineArn --output text)
```
`Wait` und `Pass` sind Platzhalter. Dort kommen echte Schritte hin, z. B. [Lambda](lambda-aufrufen.md).

## Prüfen, ob es geht
```bash
EXEC=$(aws stepfunctions start-execution --state-machine-arn $SM_ARN \
  --input '{}' \
  --query executionArn --output text)
sleep 8
aws stepfunctions describe-execution --execution-arn $EXEC \
  --query '{Status:status,Output:output,Start:startDate,Ende:stopDate}'
```
Erwartet: `SUCCEEDED`, Output `{"lager":"ok","kredit":"ok"}`, Dauer etwa 5 statt 10 Sekunden.

## Typische Fehler
- Ein Zweig scheitert, alles bricht ab → so vorgesehen, mit `Catch` am `Parallel` abfangen.
- Output ist eine Liste `[{...},{...}]` → `Output` mit `$merge` fehlt.
- `Next` zeigt aus dem Zweig hinaus → nicht erlaubt, der letzte Schritt im Zweig braucht `"End": true`.

## Aufräumen
```bash
aws stepfunctions delete-state-machine --state-machine-arn $SM_ARN
aws iam delete-role --role-name doppel-pruefung-rolle
```

## Mehr dazu
- [AWS: Parallel](https://docs.aws.amazon.com/step-functions/latest/dg/state-parallel.html)
- [Gleicher Schritt für jeden Eintrag einer Liste: Map](map-ueber-liste.md)
