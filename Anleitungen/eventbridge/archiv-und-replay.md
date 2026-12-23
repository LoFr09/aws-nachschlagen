[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Events archivieren und nochmals abspielen

**Dienst:** EventBridge · **Stichwörter:** eventbridge, archive, archiv, replay, nochmals abspielen, wiederholen, start-replay, create-archive, replay-name, retention, events verloren

## Ziel
Alle Events eines Busses aufbewahren und die eines Zeitraums erneut an die Regeln schicken.

## Voraussetzungen
Keine. Das Archiv kostet, solange es Events speichert. Plane 10 Minuten Wartezeit ein.

## Schritte in der Konsole
1. CLI-Schritt 1 und 2 ausführen (Bus und Regel).
2. **EventBridge → Archives → Create archive**: Name `shop-archiv`, Source `shop-bus`, Aufbewahrung 7 Tage → **Next**.
3. Kein Filter (alle Events) → **Create archive**.
4. Event senden (CLI-Schritt 4), 10 Minuten warten.
5. **Replays → Start new replay**: Name `replay-1`, Archiv `shop-archiv`, **All rules**, Zeitraum wählen → **Start replay**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. Bus
BUS_ARN=$(aws events create-event-bus --name shop-bus --query EventBusArn --output text)

# 2. Regel, die alles in CloudWatch Logs schreibt
aws logs create-log-group --log-group-name /aws/events/shop
cat > log-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": ["events.amazonaws.com", "delivery.logs.amazonaws.com"] },
      "Action": ["logs:CreateLogStream", "logs:PutLogEvents"],
      "Resource": "arn:aws:logs:eu-central-1:$KONTO:log-group:/aws/events/*:*"
    }
  ]
}
EOF
aws logs put-resource-policy --policy-name eventbridge-in-logs \
  --policy-document file://log-policy.json
aws events put-rule --name shop-in-logs --event-bus-name shop-bus \
  --event-pattern '{"source": ["firma.webshop"]}'
aws events put-targets --rule shop-in-logs --event-bus-name shop-bus \
  --targets "Id"="1","Arn"="arn:aws:logs:eu-central-1:$KONTO:log-group:/aws/events/shop"

# 3. Archiv
ARCHIV_ARN=$(aws events create-archive --archive-name shop-archiv \
  --event-source-arn $BUS_ARN --retention-days 7 --query ArchiveArn --output text)
aws events describe-archive --archive-name shop-archiv --query State   # warten bis ENABLED

# 4. Event senden
VON=$(date -u -d '-1 minute' +%Y-%m-%dT%H:%M:%SZ)
cat > ereignis.json <<'EOF'
[
  {
    "EventBusName": "shop-bus",
    "Source": "firma.webshop",
    "DetailType": "Bestellung erstellt",
    "Detail": "{\"id\": \"A-100\"}"
  }
]
EOF
aws events put-events --entries file://ereignis.json

# 5. Warten, dann abspielen
sleep 600
BIS=$(date -u +%Y-%m-%dT%H:%M:%SZ)
aws events start-replay --replay-name replay-1 \
  --event-source-arn $ARCHIV_ARN \
  --event-start-time $VON --event-end-time $BIS \
  --destination Arn=$BUS_ARN
```
Nur an eine bestimmte Regel: `--destination '{"Arn": "…", "FilterArns": ["ARN der Regel"]}'`.

## Prüfen, ob es geht
```bash
aws events describe-replay --replay-name replay-1 --query State
aws logs tail /aws/events/shop --since 30m
```
Erwartet: `COMPLETED`, im Log dasselbe Event zweimal. Das zweite hat das Feld `replay-name`.

## Typische Fehler
- Replay ohne Events → zu früh gestartet oder Zeitraum falsch (UTC).
- `EventCount` im Archiv ist 0 → Anzeige kann bis 24 Stunden nachhinken, trotzdem abspielen.
- Anderer Bus als Ziel → geht nicht, nur der Bus, aus dem das Archiv stammt.
- Name schon vergeben → jeder Replay braucht einen neuen Namen.
- Aktionen laufen doppelt → mit `FilterArns` nur an die gewünschte Regel schicken.

## Aufräumen
```bash
aws events delete-archive --archive-name shop-archiv
aws events remove-targets --rule shop-in-logs --event-bus-name shop-bus --ids 1
aws events delete-rule --name shop-in-logs --event-bus-name shop-bus
aws events delete-event-bus --name shop-bus
aws logs delete-resource-policy --policy-name eventbridge-in-logs
aws logs delete-log-group --log-group-name /aws/events/shop
```
Replays löscht AWS nach 90 Tagen selbst.

## Mehr dazu
- [AWS: Archiv anlegen](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-archive-event.html)
- [AWS: Events abspielen](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-replay-archived-event.html)
