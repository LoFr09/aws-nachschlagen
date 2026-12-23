[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda nach Zeitplan starten (EventBridge)

**Dienst:** Lambda, EventBridge · **Stichwörter:** lambda, zeitplan, schedule, cron, rate, eventbridge trigger, cloudwatch events, regelmässig, täglich, alle 5 minuten, add trigger

## Ziel
`report-schreiber` läuft regelmässig von selbst, z. B. alle 5 Minuten oder täglich.

## Voraussetzungen
Funktion existiert: [Funktion mit eigener Rolle erstellen](funktion-mit-eigener-rolle-erstellen.md).

## Schritte in der Konsole
Schnellster Weg direkt aus Lambda:
1. Lambda → `report-schreiber` → **Add trigger**.
2. Quelle **EventBridge (CloudWatch Events)** wählen.
3. Neue Regel anlegen, Name `report-alle-5-minuten`, Regeltyp Zeitplan (Schedule expression).
4. Ausdruck eintragen, z. B. `rate(5 minutes)` oder `cron(0 6 * * ? *)`.
5. **Add**.

Wenn die Aufgabe ausdrücklich EventBridge Scheduler verlangt, oder du die Regel in der EventBridge-Konsole anlegen sollst: [EventBridge: Zeitplan anlegen](../eventbridge/regel-mit-zeitplan.md).

## Schritte mit der CLI
Ausführlich mit beiden Varianten in [EventBridge: Zeitplan anlegen](../eventbridge/regel-mit-zeitplan.md). Kurzfassung Regel:
```bash
FUNKTION=report-schreiber
REGEL=report-alle-5-minuten
FUNKTION_ARN=$(aws lambda get-function-configuration \
  --function-name $FUNKTION --query FunctionArn --output text)

REGEL_ARN=$(aws events put-rule --name $REGEL \
  --schedule-expression "rate(5 minutes)" --query RuleArn --output text)

aws lambda add-permission --function-name $FUNKTION \
  --statement-id eventbridge-$REGEL --action lambda:InvokeFunction \
  --principal events.amazonaws.com --source-arn $REGEL_ARN

aws events put-targets --rule $REGEL --targets "Id"="1","Arn"="$FUNKTION_ARN"
```
Ausdrücke: `rate(1 minute)` (Einzahl bei 1), `rate(5 minutes)`, `cron(0 6 * * ? *)` = täglich 06:00 **UTC**. Cron hat sechs Felder, Tag im Monat oder Wochentag muss `?` sein.

## Prüfen, ob es geht
```bash
aws events list-targets-by-rule --rule report-alle-5-minuten
aws lambda get-policy --function-name report-schreiber
aws logs tail /aws/lambda/report-schreiber --since 15m
```
Erwartet: Target mit dem Funktions-ARN, Statement mit `events.amazonaws.com`, im Log alle 5 Minuten ein `START RequestId`. In der Lambda-Konsole erscheint EventBridge als Trigger im **Function overview**.

## Typische Fehler
- Regel da, Funktion läuft nie → `add-permission` fehlt.
- `ScheduleExpression is not valid` → Cron mit fünf Feldern oder `rate(1 minutes)`.
- Zeit stimmt nicht → Regeln laufen in UTC.

## Aufräumen
```bash
aws events remove-targets --rule report-alle-5-minuten --ids 1
aws events delete-rule --name report-alle-5-minuten
aws lambda remove-permission --function-name report-schreiber --statement-id eventbridge-report-alle-5-minuten
```
Zuerst Targets, dann Regel. Eine Regel mit Targets lässt sich nicht löschen.

## Passende Policys
- [Lambda-Aufruf durch EventBridge](../../Policy/lambda/lambda-aufruf-durch-eventbridge.md)
