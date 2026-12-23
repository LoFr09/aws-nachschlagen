[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Events in ein anderes Konto oder eine andere Region schicken

**Dienst:** EventBridge · **Stichwörter:** eventbridge, cross account, cross region, anderes konto, andere region, event bus policy, put-permission, events:PutEvents, zentraler bus, AccessDeniedException

## Ziel
Konto `111122223333` (Absender) schickt Bestellungen an den Bus `zentral-bus` im Konto `444455556666` (Empfänger). Dort landen sie in CloudWatch Logs.

## Voraussetzungen
Zugang zu beiden Konten, am einfachsten CloudShell in zwei Browserfenstern.

**Nur andere Region, gleiches Konto:**
- Teil A: überall dein Konto und die Zielregion einsetzen, Bus Policy (`put-permission`) weglassen.
- Teil B: in `ZIELBUS` dein Konto und die Zielregion. Die Rolle bleibt nötig.

## Schritte in der Konsole
Empfänger:
1. **EventBridge → Event buses → Create event bus**, Typ **Custom Event Bus - Classic**, Name `zentral-bus`.
2. Als Resource-based Policy den Inhalt von `bus-policy.json` (unten) einfügen, `$ABSENDER` und `$EMPFAENGER` durch die Kontonummern ersetzen → **Create**.
3. Auf `zentral-bus` eine Regel mit Ziel CloudWatch Logs anlegen: [Anleitung](regel-schreibt-in-cloudwatch-logs.md).

Absender:
1. **EventBridge → Event buses → default → Rules → Create rule → Advanced Builder**.
2. Name `bestellung-weiterleiten`, **Rule with an event pattern** → **Next**.
3. **Custom pattern (JSON editor)**, Inhalt von `pattern.json` (unten) einfügen → **Next**.
4. **EventBridge event bus → Event bus in a different account or Region**, ARN `arn:aws:events:eu-central-1:444455556666:event-bus/zentral-bus` mit der Kontonummer des Empfängers.
5. **Create a new role for this specific resource** → **Next** bis **Create rule**.

## Schritte mit der CLI
**Teil A, im Empfängerkonto:**
```bash
export AWS_REGION=eu-central-1
ABSENDER=111122223333     # Kontonummer Absender
EMPFAENGER=444455556666   # Kontonummer Empfänger

# 1. Bus mit Policy
aws events create-event-bus --name zentral-bus
cat > bus-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AbsenderDarfSenden",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::$ABSENDER:root" },
      "Action": "events:PutEvents",
      "Resource": "arn:aws:events:eu-central-1:$EMPFAENGER:event-bus/zentral-bus"
    }
  ]
}
EOF
aws events put-permission --event-bus-name zentral-bus --policy file://bus-policy.json

# 2. Log Group mit Policy
aws logs create-log-group --log-group-name /aws/events/zentral
cat > log-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": ["events.amazonaws.com", "delivery.logs.amazonaws.com"] },
      "Action": ["logs:CreateLogStream", "logs:PutLogEvents"],
      "Resource": "arn:aws:logs:eu-central-1:$EMPFAENGER:log-group:/aws/events/*:*"
    }
  ]
}
EOF
aws logs put-resource-policy --policy-name eventbridge-in-logs \
  --policy-document file://log-policy.json

# 3. Regel auf dem Bus
aws events put-rule --name alles-vom-absender --event-bus-name zentral-bus \
  --event-pattern "{\"account\": [\"$ABSENDER\"]}"
aws events put-targets --rule alles-vom-absender --event-bus-name zentral-bus \
  --targets "Id"="1","Arn"="arn:aws:logs:eu-central-1:$EMPFAENGER:log-group:/aws/events/zentral"
```

**Teil B, im Absenderkonto:**
```bash
export AWS_REGION=eu-central-1
ZIELBUS=arn:aws:events:eu-central-1:444455556666:event-bus/zentral-bus   # Kontonummer Empfänger

# 1. Rolle für die Regel
cat > trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "events.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
aws iam create-role --role-name bus-weiterleiten-rolle --assume-role-policy-document file://trust.json
cat > rechte.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "events:PutEvents",
      "Resource": "$ZIELBUS"
    }
  ]
}
EOF
aws iam put-role-policy --role-name bus-weiterleiten-rolle \
  --policy-name rechte --policy-document file://rechte.json
ROLLE_ARN=$(aws iam get-role --role-name bus-weiterleiten-rolle --query Role.Arn --output text)
sleep 10

# 2. Regel
cat > pattern.json <<'EOF'
{
  "source": ["firma.webshop"],
  "detail-type": ["Bestellung erstellt"]
}
EOF
aws events put-rule --name bestellung-weiterleiten --event-pattern file://pattern.json
aws events put-targets --rule bestellung-weiterleiten \
  --targets "Id"="1","Arn"="$ZIELBUS","RoleArn"="$ROLLE_ARN"
```

## Prüfen, ob es geht
Im Absenderkonto:
```bash
cat > ereignis.json <<'EOF'
[
  {
    "Source": "firma.webshop",
    "DetailType": "Bestellung erstellt",
    "Detail": "{\"id\": \"A-100\", \"betrag\": 250}"
  }
]
EOF
aws events put-events --entries file://ereignis.json
```
Im Empfängerkonto:
```bash
aws logs tail /aws/events/zentral --since 10m
```
Erwartet: das Event mit `"account":"111122223333"`.

## Typische Fehler
- Kommt nicht an → Bus Policy beim Empfänger nennt das falsche Konto oder den falschen Bus.
- `FailedInvocations` beim Absender → `RoleArn` fehlt oder `events:PutEvents` zeigt auf die falsche ARN.
- Bus erhält das Event, Regel nicht → Regel liegt auf `default` statt auf `zentral-bus`.
- Andere Region abgelehnt → Zielbus muss vom Typ **Classic** sein.

## Aufräumen
Absenderkonto:
```bash
aws events remove-targets --rule bestellung-weiterleiten --ids 1
aws events delete-rule --name bestellung-weiterleiten
aws iam delete-role-policy --role-name bus-weiterleiten-rolle --policy-name rechte
aws iam delete-role --role-name bus-weiterleiten-rolle
```
Empfängerkonto:
```bash
aws events remove-targets --rule alles-vom-absender --event-bus-name zentral-bus --ids 1
aws events delete-rule --name alles-vom-absender --event-bus-name zentral-bus
aws events delete-event-bus --name zentral-bus
aws logs delete-resource-policy --policy-name eventbridge-in-logs
aws logs delete-log-group --log-group-name /aws/events/zentral
```

## Mehr dazu
- [AWS: Events zwischen Konten](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-cross-account.html)
- [AWS: Events zwischen Regionen](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-cross-region.html)
- [Eigener Event Bus](eigener-event-bus-und-events-senden.md)
