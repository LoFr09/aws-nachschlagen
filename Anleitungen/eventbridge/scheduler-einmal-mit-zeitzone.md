[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Einmal zu einer bestimmten Zeit ausführen, mit Zeitzone

**Dienst:** EventBridge Scheduler, SQS · **Stichwörter:** eventbridge scheduler, einmalig, one-time schedule, at, zeitzone, europe/zurich, action-after-completion, delete, erinnerung, sommerzeit, scheduler.amazonaws.com

## Ziel
Ein Zeitplan schickt genau einmal eine Nachricht in die Queue `erinnerung-queue` und löscht sich danach selbst.

## Voraussetzungen
Keine.

## Schritte in der Konsole
1. **SQS → Create queue**: **Standard**, Name `erinnerung-queue`.
2. **EventBridge → Scheduler → Schedules → Create schedule**, Name `erinnerung-einmal`.
3. **One-time schedule**, Datum, Zeit, Zeitzone `Europe/Zurich`, **Flexible time window: Off** → **Next**.
4. **Templated targets → Amazon SQS SendMessage**, Queue `erinnerung-queue`, Text eintragen → **Next**.
5. **Action after schedule completion: DELETE**, neue Rolle anlegen lassen → **Next** → **Create schedule**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. Queue
QUEUE_URL=$(aws sqs create-queue --queue-name erinnerung-queue --query QueueUrl --output text)

# 2. Rolle
cat > trust.json <<'EOF'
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
aws iam create-role --role-name erinnerung-rolle --assume-role-policy-document file://trust.json
cat > rechte.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:eu-central-1:$KONTO:erinnerung-queue"
    }
  ]
}
EOF
aws iam put-role-policy --role-name erinnerung-rolle \
  --policy-name rechte --policy-document file://rechte.json
sleep 10

# 3. Zeitplan
cat > ziel.json <<EOF
{
  "Arn": "arn:aws:sqs:eu-central-1:$KONTO:erinnerung-queue",
  "RoleArn": "arn:aws:iam::$KONTO:role/erinnerung-rolle",
  "Input": "Wartung beginnt"
}
EOF
ZEIT=$(TZ=Europe/Zurich date -d '+3 minutes' +%Y-%m-%dT%H:%M:%S)   # oder fest: 2027-03-01T08:00:00
aws scheduler create-schedule --name erinnerung-einmal \
  --schedule-expression "at($ZEIT)" \
  --schedule-expression-timezone Europe/Zurich \
  --flexible-time-window Mode=OFF \
  --action-after-completion DELETE \
  --target file://ziel.json
```

## Prüfen, ob es geht
```bash
sleep 240
aws sqs receive-message --queue-url $QUEUE_URL --wait-time-seconds 20 --query 'Messages[0].Body'
aws scheduler list-schedules --query 'Schedules[].Name'
```
Erwartet: `Wartung beginnt`. `erinnerung-einmal` verschwindet kurz danach aus der Liste.

## Typische Fehler
- Zeitplan abgelehnt → Format ist `at(2027-03-01T08:00:00)`, ohne `Z` und ohne `+01:00`.
- Eine oder zwei Stunden daneben → `--schedule-expression-timezone` fehlt, dann gilt UTC.
- Nichts kommt an → Vertrauen muss `scheduler.amazonaws.com` heissen, nicht `events.amazonaws.com`.
- Bis zu einer Minute zu spät → normal.

## Aufräumen
```bash
aws scheduler delete-schedule --name erinnerung-einmal   # nur falls noch vorhanden
aws iam delete-role-policy --role-name erinnerung-rolle --policy-name rechte
aws iam delete-role --role-name erinnerung-rolle
aws sqs delete-queue --queue-url $QUEUE_URL
```

## Mehr dazu
- [AWS: Arten von Zeitplänen](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html)
- [AWS: Zeitplan nach Ablauf löschen](https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-schedule-delete.html)
- [Wiederkehrender Zeitplan](aufgaben/zeitplan-mit-scheduler.md)
