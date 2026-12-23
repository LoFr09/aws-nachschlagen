[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlersuche: Regel löst nicht aus

**Dienst:** EventBridge · **Stichwörter:** eventbridge, fehlersuche, regel löst nicht aus, rule not triggered, failedinvocations, matchedevents, triggeredrules, target wird nicht aufgerufen, event kommt nicht an, disabled, test-event-pattern

## Ziel
Herausfinden, ob das Event fehlt, das Pattern nicht passt oder das Ziel nicht aufgerufen werden darf.

## Voraussetzungen
Name der Regel und ihres Busses.

## Der Reihe nach prüfen
```bash
export AWS_REGION=eu-central-1
REGEL=ec2-in-logs   # deine Regel
BUS=default         # oder dein Bus

# 1. Eingeschaltet? Richtiger Bus? Pattern ansehen
aws events describe-rule --name $REGEL --event-bus-name $BUS

# 2. Hat sie ein Ziel, stimmen ARN und RoleArn?
aws events list-targets-by-rule --rule $REGEL --event-bus-name $BUS

# 3. Metriken der letzten Stunde
for M in TriggeredRules Invocations FailedInvocations; do
  echo $M
  aws cloudwatch get-metric-statistics --namespace AWS/Events --metric-name $M \
    --dimensions Name=RuleName,Value=$REGEL --period 3600 --statistics Sum \
    --start-time $(date -u -d '-1 hour' +%Y-%m-%dT%H:%M:%SZ) \
    --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ) --query 'Datapoints[].Sum'
done
```
Bei einem eigenen Bus bei `--dimensions` zusätzlich `Name=EventBusName,Value=$BUS` angeben.

| Befund | Ursache | Weiter mit |
|---|---|---|
| `State` ist `DISABLED` | Regel aus | `aws events enable-rule --name $REGEL --event-bus-name $BUS` |
| Keine Werte bei `TriggeredRules` | Event kommt nicht oder Pattern passt nicht | Schritt 4 |
| `FailedInvocations` über 0 | Ziel darf nicht aufgerufen werden | Schritt 5 |
| `Invocations` ohne Fehler | EventBridge ist in Ordnung | Logs des Ziels lesen |

**4. Event ansehen.** Eine zweite Regel mit weitem Pattern (nur `source`) [in CloudWatch Logs schreiben lassen](regel-schreibt-in-cloudwatch-logs.md), Ereignis auslösen, Event mit dem Pattern vergleichen und [testen](event-pattern-filter-varianten.md).

**5. Rechte am Ziel prüfen.**

| Ziel | Braucht |
|---|---|
| Lambda | Resource Policy für `events.amazonaws.com`, prüfen mit `aws lambda get-policy --function-name …` |
| SNS, SQS | Topic Policy oder Queue Policy für `events.amazonaws.com` |
| CloudWatch Logs | Resource Policy, `aws logs describe-resource-policies` |
| Step Functions, ECS, API Destination, anderer Bus | `RoleArn` am Target, Rolle vertraut `events.amazonaws.com` |

Bei Lambda fehlt das Recht am häufigsten:
```bash
FUNKTION=meine-funktion
REGEL_ARN=$(aws events describe-rule --name $REGEL --event-bus-name $BUS --query Arn --output text)
aws lambda add-permission --function-name $FUNKTION --statement-id eventbridge \
  --action lambda:InvokeFunction --principal events.amazonaws.com --source-arn $REGEL_ARN
```

## Prüfen, ob es geht
Ereignis nochmals auslösen, 5 Minuten warten, Schritt 3 wiederholen. Erwartet: `TriggeredRules` und `Invocations` haben Werte, `FailedInvocations` bleibt leer.

## Typische Fehler
- Events von AWS-Diensten auf eigenem Bus erwartet → sie kommen immer auf `default` an.
- Events von IAM oder Route 53 fehlen → die gibt es nur in `us-east-1`.
- S3-Events fehlen → am Bucket [EventBridge einschalten](s3-events-ueber-eventbridge.md).
- Gerade erst geändert → kurz warten, neue Regeln wirken nicht sofort.
- Zeitplan-Regel zur falschen Stunde → Regeln rechnen in UTC, [Scheduler](aufgaben/zeitplan-mit-scheduler.md) kennt Zeitzonen.

## Aufräumen
Zweite Regel und Log Group aus Schritt 4 löschen, falls angelegt. Das Lambda-Recht bleibt, solange die Regel es braucht.

## Mehr dazu
- [AWS: EventBridge-Fehlersuche](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-troubleshooting.html)
- [AWS: Metriken](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-monitoring.html)
- [Lambda-Aufruf durch EventBridge](../../Policy/lambda/lambda-aufruf-durch-eventbridge.md)
