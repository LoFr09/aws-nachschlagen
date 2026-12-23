[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Warten: Sekunden oder bis zu einem Zeitpunkt

**Dienst:** Step Functions · **Stichwörter:** step functions, wait, warten, pause, seconds, timestamp, zeitpunkt, verzögerung, delay, utc, iso 8601

## Ziel
State Machine `warte-ablauf` wartet zuerst eine Anzahl Sekunden, dann bis zu einem Zeitpunkt. Beides kommt aus dem Input.

## Voraussetzungen
Keine.

## Schritte in der Konsole
1. **Step Functions → State machines → Create state machine → Create from blank**.
2. Name `warte-ablauf`, Typ **Standard** → **Continue**.
3. Auf **Code** wechseln und den Inhalt von `ablauf.json` (unten) einfügen.
4. **Create** → im Dialog **Confirm**. Die Konsole legt die Rolle an.
5. **Start execution** → Input `{"sekunden": 5, "zeitpunkt": "2027-03-01T08:00:00Z"}` mit einem nahen Zeitpunkt in UTC → **Start execution**.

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
aws iam create-role --role-name warte-ablauf-rolle --assume-role-policy-document file://trust.json

# 2. Ablauf
cat > ablauf.json <<'EOF'
{
  "QueryLanguage": "JSONata",
  "StartAt": "SekundenWarten",
  "States": {
    "SekundenWarten": {
      "Type": "Wait",
      "Seconds": "{% $states.input.sekunden %}",
      "Next": "BisZeitpunkt"
    },
    "BisZeitpunkt": {
      "Type": "Wait",
      "Timestamp": "{% $states.input.zeitpunkt %}",
      "Next": "Fertig"
    },
    "Fertig": { "Type": "Succeed" }
  }
}
EOF

# 3. State Machine
sleep 10
SM_ARN=$(aws stepfunctions create-state-machine --name warte-ablauf \
  --definition file://ablauf.json \
  --role-arn arn:aws:iam::$KONTO:role/warte-ablauf-rolle \
  --query stateMachineArn --output text)
```
Feste Werte gehen auch: `"Seconds": 10` oder `"Timestamp": "2027-03-01T08:00:00Z"`.

## Prüfen, ob es geht
```bash
ZEIT=$(date -u -d '+1 minute' +%Y-%m-%dT%H:%M:%SZ)
EXEC=$(aws stepfunctions start-execution --state-machine-arn $SM_ARN \
  --input "{\"sekunden\": 5, \"zeitpunkt\": \"$ZEIT\"}" \
  --query executionArn --output text)
aws stepfunctions describe-execution --execution-arn $EXEC --query status
sleep 65
aws stepfunctions describe-execution --execution-arn $EXEC --query '[status,startDate,stopDate]'
```
Erwartet: zuerst `RUNNING`, danach `SUCCEEDED` mit etwa 1 Minute Unterschied.

## Typische Fehler
- Eine oder zwei Stunden daneben → `Z` heisst UTC. Schweizer Zeit mit Versatz schreiben, z. B. `2027-03-01T09:00:00+01:00`.
- Zeitpunkt ungültig → grosses `T` zwischen Datum und Zeit, am Schluss `Z` oder Versatz.
- `Seconds` ungültig → muss eine ganze Zahl sein, nicht `"5"` als Text.
- Express-Ablauf bricht ab → Express läuft höchstens 5 Minuten, zum langen Warten Standard nehmen.

## Aufräumen
```bash
aws stepfunctions delete-state-machine --state-machine-arn $SM_ARN
aws iam delete-role --role-name warte-ablauf-rolle
```

## Mehr dazu
- [AWS: Wait](https://docs.aws.amazon.com/step-functions/latest/dg/state-wait.html)
- [Auf eine Bestätigung warten](auf-bestaetigung-warten-mit-task-token.md)
- [Zu einer festen Zeit starten](start-per-eventbridge-und-zeitplan.md)
