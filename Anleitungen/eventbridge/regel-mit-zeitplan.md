[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole-regel) · [CLI](#schritte-mit-der-cli-regel) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# EventBridge: Zeitplan anlegen (Regel oder Scheduler)

**Dienst:** EventBridge · **Stichwörter:** eventbridge, zeitplan, schedule, cron, rate, scheduled rule, eventbridge scheduler, put-rule, put-targets, create-schedule, täglich, alle 5 minuten, utc, zeitzone

## Ziel
Ein Ziel (hier die Funktion `report-schreiber`) regelmässig starten, z. B. alle 5 Minuten oder jeden Tag um 06:00.

Es gibt zwei Wege. **Scheduled Rule** (Regel mit Zeitplan auf dem Default Bus) ist die ältere Art, AWS nennt sie «legacy», sie funktioniert aber weiter. **EventBridge Scheduler** ist die neuere Art, kann Zeitzonen und braucht eine eigene Rolle. Nimm, was die Aufgabe verlangt. Steht «Regel» oder «rule», ist der erste Weg gemeint.

## Voraussetzungen
Funktion existiert: [Funktion mit eigener Rolle erstellen](../lambda/funktion-mit-eigener-rolle-erstellen.md).

## Ausdrücke
| Was | Ausdruck |
|---|---|
| Alle 5 Minuten | `rate(5 minutes)` |
| Jede Minute | `rate(1 minute)` (Einzahl bei 1) |
| Jede Stunde | `rate(1 hour)` |
| Täglich 06:00 UTC | `cron(0 6 * * ? *)` |
| Mo–Fr 18:00 UTC | `cron(0 18 ? * MON-FRI *)` |
| Alle 15 Minuten | `cron(0/15 * * * ? *)` |

Cron hat **sechs** Felder: Minuten, Stunden, Tag im Monat, Monat, Wochentag, Jahr. Tag im Monat und Wochentag gehen nicht beide mit Wert oder `*`: eines davon muss `?` sein. Regeln laufen in **UTC**. 06:00 Schweizer Zeit ist im Winter 05:00 UTC, im Sommer 04:00 UTC. Der Scheduler kann stattdessen eine Zeitzone wie `Europe/Zurich`.

## Schritte in der Konsole (Regel)
1. Amazon EventBridge → **Rules** → **Create rule**.
2. Name `report-alle-5-minuten`, Event bus `default`, Rule type **Schedule**.
3. Erscheint der Hinweis auf EventBridge Scheduler: für eine Regel die Option für die alte Scheduled Rule wählen (Wortlaut in der Konsole kann sich ändern).
4. Schedule pattern: regelmässige Rate `5 minutes` oder Cron-Ausdruck.
5. Target: **AWS service** → **Lambda function** → `report-schreiber`.
6. Durchklicken bis **Create rule**.
7. Mit `aws lambda get-policy --function-name report-schreiber` prüfen, ob ein Statement für `events.amazonaws.com` da ist. Fehlt es, `add-permission` wie unten ausführen.

## Schritte in der Konsole (Scheduler)
1. Amazon EventBridge → **Scheduler** → **Schedules** → **Create schedule**.
2. Name, Wiederholung (**Recurring schedule**), Cron oder Rate, Zeitzone, **Flexible time window** auf **Off**.
3. Target **AWS Lambda Invoke** → `report-schreiber`.
4. Bei den Berechtigungen eine neue Rolle anlegen lassen oder eine bestehende wählen → **Create schedule**.

## Schritte mit der CLI (Regel)
```bash
REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
FUNKTION=report-schreiber
REGEL=report-alle-5-minuten

FUNKTION_ARN=$(aws lambda get-function-configuration \
  --function-name $FUNKTION --query FunctionArn --output text)

# 1. Regel mit Zeitplan, ARN merken
REGEL_ARN=$(aws events put-rule \
  --name $REGEL \
  --schedule-expression "rate(5 minutes)" \
  --state ENABLED \
  --query RuleArn --output text)

# 2. EventBridge darf die Funktion aufrufen
aws lambda add-permission \
  --function-name $FUNKTION \
  --statement-id eventbridge-$REGEL \
  --action lambda:InvokeFunction \
  --principal events.amazonaws.com \
  --source-arn $REGEL_ARN

# 3. Funktion als Ziel eintragen
aws events put-targets \
  --rule $REGEL \
  --targets "Id"="1","Arn"="$FUNKTION_ARN"
```

## Schritte mit der CLI (Scheduler)
```bash
FUNKTION_ARN=$(aws lambda get-function-configuration \
  --function-name report-schreiber --query FunctionArn --output text)

# 1. Rolle, die der Scheduler übernimmt
cat > vertrauen-scheduler.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "scheduler.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
python3 -m json.tool vertrauen-scheduler.json > /dev/null && echo "JSON ok"
SCHED_ROLLE_ARN=$(aws iam create-role \
  --role-name report-scheduler-rolle \
  --assume-role-policy-document file://vertrauen-scheduler.json \
  --query Role.Arn --output text)

# 2. Rolle darf genau diese Funktion aufrufen
cat > scheduler-rechte.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "lambda:InvokeFunction",
      "Resource": "$FUNKTION_ARN"
    }
  ]
}
EOF
python3 -m json.tool scheduler-rechte.json > /dev/null && echo "JSON ok"
aws iam put-role-policy \
  --role-name report-scheduler-rolle \
  --policy-name lambda-aufrufen \
  --policy-document file://scheduler-rechte.json

# 3. Ziel als Datei
cat > ziel.json <<EOF
{
  "Arn": "$FUNKTION_ARN",
  "RoleArn": "$SCHED_ROLLE_ARN",
  "Input": "{\"quelle\": \"zeitplan\"}"
}
EOF
python3 -m json.tool ziel.json > /dev/null && echo "JSON ok"

# 4. Zeitplan: täglich 06:00 Schweizer Zeit
aws scheduler create-schedule \
  --name report-taeglich \
  --schedule-expression "cron(0 6 * * ? *)" \
  --schedule-expression-timezone Europe/Zurich \
  --flexible-time-window Mode=OFF \
  --target file://ziel.json
```

## Prüfen, ob es geht
```bash
aws events describe-rule --name report-alle-5-minuten --query '{Zeitplan:ScheduleExpression,Status:State}'
aws events list-targets-by-rule --rule report-alle-5-minuten
aws lambda get-policy --function-name report-schreiber
```
Erwartet: `rate(5 minutes)`, `ENABLED`, ein Target mit dem Funktions-ARN, in der Policy ein Statement mit `events.amazonaws.com`. Nach dem nächsten Zeitpunkt: `aws logs tail /aws/lambda/report-schreiber --since 10m` zeigt einen Aufruf.

In CloudWatch unter den Metriken des Namespace `AWS/Events` zeigt die Regel `Invocations` und `FailedInvocations`.

## Typische Fehler
- Regel feuert, Funktion läuft nicht, `FailedInvocations` steigt → Berechtigung auf der Funktion fehlt (`add-permission`) bzw. beim Scheduler fehlt `lambda:InvokeFunction` in der Rolle.
- `Parameter ScheduleExpression is not valid` → Cron mit fünf statt sechs Feldern, oder `*` in Tag und Wochentag zugleich statt `?`, oder `rate(1 minutes)`.
- Läuft eine oder zwei Stunden zu früh/spät → Regel rechnet in UTC.
- Zeitplan-Regel auf einem eigenen Event Bus angelegt → für Zeitpläne den Bus `default` nehmen (ohne `--event-bus-name`).

## Aufräumen
```bash
# Regel: zuerst Targets entfernen, dann Regel löschen
aws events remove-targets --rule report-alle-5-minuten --ids 1
aws events delete-rule --name report-alle-5-minuten
aws lambda remove-permission --function-name report-schreiber --statement-id eventbridge-report-alle-5-minuten

# Scheduler
aws scheduler delete-schedule --name report-taeglich
aws iam delete-role-policy --role-name report-scheduler-rolle --policy-name lambda-aufrufen
aws iam delete-role --role-name report-scheduler-rolle
```

## Passende Policys
- [Lambda-Aufruf durch EventBridge](../../Policy/lambda/lambda-aufruf-durch-eventbridge.md)
- [Vertrauen für EventBridge](../../Policy/vertrauen/trust-eventbridge.md)
- [SNS-Topic-Policy für EventBridge](../../Policy/sqs-sns/sns-topic-policy-eventbridge.md)
