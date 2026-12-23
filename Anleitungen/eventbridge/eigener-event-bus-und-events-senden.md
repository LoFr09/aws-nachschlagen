[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Eigener Event Bus, Regel darauf und Event per CLI senden

**Dienst:** EventBridge · **Stichwörter:** eventbridge, event bus, custom event bus, eigener bus, put-events, event senden, source, detail-type, detail, regel auf bus, event-bus-name, FailedEntryCount, custom event

## Ziel
Eigenen Bus `webshop-bus` anlegen, darauf eine Regel für Ereignisse mit `source` = `firma.webshop` und `detail-type` = `Bestellung erstellt`, Ziel ist die Funktion `report-schreiber`. Dann ein Ereignis per CLI senden.

## Voraussetzungen
Funktion existiert: [Funktion mit eigener Rolle erstellen](../lambda/funktion-mit-eigener-rolle-erstellen.md).

Ein Ereignis besteht aus `Source` (wer schickt), `DetailType` (was ist passiert), `Detail` (Inhalt als JSON-**String**) und `EventBusName`. Ohne `EventBusName` geht das Ereignis an den Bus `default`, und Regeln auf `webshop-bus` sehen es nicht.

## Schritte in der Konsole
1. Amazon EventBridge → **Event buses** → **Create event bus** → Name `webshop-bus` → **Create**.
2. **Rules** → oben Event bus `webshop-bus` wählen → **Create rule** → Name `bestellung-an-lambda`, Rule type **Rule with an event pattern**.
3. Event source **Other** (eigene Ereignisse), **Custom pattern (JSON editor)**, Pattern einfügen (siehe unten).
4. Target **AWS service** → **Lambda function** → `report-schreiber` → **Create rule**.
5. Senden: **Event buses** → **Send events** → Event bus `webshop-bus`, Event source `firma.webshop`, Detail type `Bestellung erstellt`, Event detail `{"bestellung": "A-100"}` → **Send**.

## Schritte mit der CLI
```bash
BUS=webshop-bus
REGEL=bestellung-an-lambda
FUNKTION=report-schreiber

FUNKTION_ARN=$(aws lambda get-function-configuration \
  --function-name $FUNKTION --query FunctionArn --output text)

# 1. Bus anlegen
aws events create-event-bus --name $BUS

# 2. Pattern
cat > pattern.json <<'EOF'
{
  "source": ["firma.webshop"],
  "detail-type": ["Bestellung erstellt"]
}
EOF
python3 -m json.tool pattern.json > /dev/null && echo "JSON ok"

# 3. Regel AUF DEM EIGENEN BUS (ohne --event-bus-name landet sie auf default)
REGEL_ARN=$(aws events put-rule \
  --name $REGEL \
  --event-bus-name $BUS \
  --event-pattern file://pattern.json \
  --query RuleArn --output text)
echo $REGEL_ARN   # Aufbau: arn:aws:events:eu-central-1:111122223333:rule/webshop-bus/bestellung-an-lambda

# 4. EventBridge darf die Funktion aufrufen
aws lambda add-permission \
  --function-name $FUNKTION \
  --statement-id eventbridge-$REGEL \
  --action lambda:InvokeFunction \
  --principal events.amazonaws.com \
  --source-arn $REGEL_ARN

# 5. Ziel (auch hier den Bus angeben)
aws events put-targets \
  --rule $REGEL \
  --event-bus-name $BUS \
  --targets "Id"="1","Arn"="$FUNKTION_ARN"

# 6. Ereignis senden. Detail ist ein JSON-STRING, darum \" innen.
cat > ereignis.json <<'EOF'
[
  {
    "Source": "firma.webshop",
    "DetailType": "Bestellung erstellt",
    "Detail": "{\"bestellung\": \"A-100\", \"betrag\": 49.9}",
    "EventBusName": "webshop-bus"
  }
]
EOF
python3 -m json.tool ereignis.json > /dev/null && echo "JSON ok"
aws events put-events --entries file://ereignis.json
```

## Prüfen, ob es geht
Ausgabe von `put-events`: `"FailedEntryCount": 0` und eine `EventId`. Danach:
```bash
aws events list-rules --event-bus-name webshop-bus --query 'Rules[].{Name:Name,Status:State}'
aws events list-targets-by-rule --rule bestellung-an-lambda --event-bus-name webshop-bus
aws logs tail /aws/lambda/report-schreiber --since 5m
```
Erwartet: Regel `ENABLED`, Target mit der Funktion, im Log ein Event mit `"detail-type": "Bestellung erstellt"` und `"detail": {"bestellung": "A-100", ...}`.

Pattern ohne Senden prüfen: [Regel mit Event Pattern](regel-mit-event-pattern.md), Abschnitt `test-event-pattern`.

## Typische Fehler
- `FailedEntryCount: 0`, aber Funktion läuft nicht → Ereignis ging an `default` (`EventBusName` fehlt) oder Regel liegt auf `default` → bei `put-rule`, `put-targets` und `put-events` immer den Bus angeben.
- Regel greift nicht → Pattern-Werte stimmen nicht genau (Gross-/Kleinschreibung, Leerzeichen in `Bestellung erstellt`) oder nicht in `[...]`.
- `Detail` ungültig → Detail als JSON-Objekt statt als String übergeben → mit `\"` innen als String.
- `put-targets` oder `list-targets-by-rule` findet die Regel nicht → `--event-bus-name` vergessen.
- `FailedInvocations` steigt → `add-permission` fehlt oder `--source-arn` ohne den Busnamen im Pfad.

## Aufräumen
```bash
aws events remove-targets --rule bestellung-an-lambda --event-bus-name webshop-bus --ids 1
aws events delete-rule --name bestellung-an-lambda --event-bus-name webshop-bus
aws events delete-event-bus --name webshop-bus
aws lambda remove-permission --function-name report-schreiber --statement-id eventbridge-bestellung-an-lambda
```
Reihenfolge: Targets, Regeln, dann Bus. Ein Bus mit Regeln lässt sich nicht löschen.

## Passende Policys
- [Lambda-Aufruf durch EventBridge](../../Policy/lambda/lambda-aufruf-durch-eventbridge.md)
- [Vertrauen für EventBridge](../../Policy/vertrauen/trust-eventbridge.md)
- [SNS-Topic-Policy für EventBridge](../../Policy/sqs-sns/sns-topic-policy-eventbridge.md)
