[Startseite](../../README.md) · [Step Functions](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# State Machine per Ereignis und per Zeitplan starten

**Dienst:** Step Functions, EventBridge · **Stichwörter:** step functions, eventbridge, regel, rule, scheduler, zeitplan, cron, automatisch starten, states:StartExecution, trigger, events.amazonaws.com, scheduler.amazonaws.com

## Ziel
State Machine `hallo-ablauf` startet bei jedem Ereignis «Bestellung erstellt» und zusätzlich jeden Tag um 06:00 Schweizer Zeit.

## Voraussetzungen
Eine State Machine vom Typ Standard, hier `hallo-ablauf` aus [Erste State Machine anlegen](erste-state-machine-anlegen.md).

## Schritte in der Konsole
Ereignis:
1. **EventBridge → Event buses → default → Rules → Create rule → Advanced Builder**.
2. Name `bestellung-startet-ablauf`, **Rule with an event pattern** → **Next**.
3. **Custom pattern (JSON editor)**, Inhalt von `pattern.json` (unten) einfügen → **Next**.
4. **AWS service → Step Functions state machine** → `hallo-ablauf`, **Create a new role for this specific resource** → **Next** bis **Create rule**.

Zeitplan:
1. **EventBridge → Scheduler → Schedules → Create schedule**, Name `ablauf-taeglich`.
2. **Recurring schedule → Cron-based schedule**: `0 6 * * ? *`, Zeitzone `Europe/Zurich`, **Flexible time window: Off** → **Next**.
3. **Templated targets → StartExecution** → `hallo-ablauf`, Input `{"quelle": "zeitplan"}` → **Next**.
4. Neue Rolle anlegen lassen → **Next** → **Create schedule**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
SM_ARN=arn:aws:states:$AWS_REGION:$KONTO:stateMachine:hallo-ablauf   # deine State Machine

# 1. Eine Rolle für EventBridge und Scheduler
cat > trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": ["events.amazonaws.com", "scheduler.amazonaws.com"] },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
aws iam create-role --role-name ablauf-starter-rolle --assume-role-policy-document file://trust.json
cat > rechte.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "states:StartExecution",
      "Resource": "$SM_ARN"
    }
  ]
}
EOF
aws iam put-role-policy --role-name ablauf-starter-rolle \
  --policy-name rechte --policy-document file://rechte.json
STARTER=arn:aws:iam::$KONTO:role/ablauf-starter-rolle
sleep 10

# 2. Regel für das Ereignis
cat > pattern.json <<'EOF'
{
  "source": ["firma.webshop"],
  "detail-type": ["Bestellung erstellt"]
}
EOF
aws events put-rule --name bestellung-startet-ablauf --event-pattern file://pattern.json
aws events put-targets --rule bestellung-startet-ablauf \
  --targets "Id"="1","Arn"="$SM_ARN","RoleArn"="$STARTER"

# 3. Zeitplan
cat > ziel.json <<EOF
{
  "Arn": "$SM_ARN",
  "RoleArn": "$STARTER",
  "Input": "{\"quelle\": \"zeitplan\"}"
}
EOF
aws scheduler create-schedule --name ablauf-taeglich \
  --schedule-expression "cron(0 6 * * ? *)" \
  --schedule-expression-timezone Europe/Zurich \
  --flexible-time-window Mode=OFF --target file://ziel.json
```

## Prüfen, ob es geht
```bash
cat > ereignis.json <<'EOF'
[
  {
    "Source": "firma.webshop",
    "DetailType": "Bestellung erstellt",
    "Detail": "{\"id\": \"A-100\"}"
  }
]
EOF
aws events put-events --entries file://ereignis.json
sleep 10
aws stepfunctions list-executions --state-machine-arn $SM_ARN --query 'executions[].[name,status]' --output table
```
Erwartet: `FailedEntryCount` 0 und eine Ausführung mit `SUCCEEDED`. Zeitplan testen: in der Konsole bei `ablauf-taeglich` **Edit**, kurz auf `rate(1 minute)` stellen, danach zurück.

## Typische Fehler
- Keine Ausführung, `FailedInvocations` steigt → `RoleArn` fehlt am Target oder `states:StartExecution` fehlt in der Rolle.
- Zeitplan startet nicht → im Vertrauen fehlt `scheduler.amazonaws.com`.
- Falsche Stunde → Zeitzone fehlt, dann gilt UTC.
- Daten nicht gefunden → beim Ereignis liegen sie unter `$states.input.detail`.

## Aufräumen
```bash
aws scheduler delete-schedule --name ablauf-taeglich
aws events remove-targets --rule bestellung-startet-ablauf --ids 1
aws events delete-rule --name bestellung-startet-ablauf
aws iam delete-role-policy --role-name ablauf-starter-rolle --policy-name rechte
aws iam delete-role --role-name ablauf-starter-rolle
```
Die State Machine wie in ihrer Anleitung löschen.

## Mehr dazu
- [AWS: Step Functions durch Ereignisse starten](https://docs.aws.amazon.com/step-functions/latest/dg/tutorial-cloudwatch-events-s3.html)
- [AWS: Ziele im Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-targets-templated.html)
- [Regel löst nicht aus](../eventbridge/fehlersuche-regel-loest-nicht-aus.md)
