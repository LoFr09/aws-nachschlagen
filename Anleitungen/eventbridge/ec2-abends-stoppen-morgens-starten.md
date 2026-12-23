[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# EC2 abends stoppen und morgens starten, ohne Lambda

**Dienst:** EventBridge Scheduler, EC2 · **Stichwörter:** eventbridge scheduler, ec2 stoppen, ec2 starten, stopinstances, startinstances, kosten sparen, feierabend, cron, universal target, aws-sdk:ec2:stopInstances, automatisch ausschalten

## Ziel
Eine Instanz stoppt Montag bis Freitag um 19:00 und startet um 07:00, Schweizer Zeit.

## Voraussetzungen
Eine EC2-Instanz mit EBS-Volume. Gestoppt kosten Volume und Elastic IP weiter.

## Schritte in der Konsole
1. Rolle `ec2-zeitplan-rolle` anlegen (CLI-Schritt 1).
2. **EventBridge → Scheduler → Schedules → Create schedule**, Name `ec2-stoppen`.
3. **Recurring schedule → Cron-based schedule**: `0 19 ? * MON-FRI *`, Zeitzone `Europe/Zurich`, **Flexible time window: Off** → **Next**.
4. **All APIs → Amazon EC2 → StopInstances**, Input `{"InstanceIds": ["i-0123456789abcdef0"]}` mit deiner ID → **Next**.
5. **Use existing role** → `ec2-zeitplan-rolle` → **Next** → **Create schedule**.
6. Schritt 2 bis 5 wiederholen: Name `ec2-starten`, `0 7 ? * MON-FRI *`, **StartInstances**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
INSTANZ=i-0123456789abcdef0   # deine Instanz

# 1. Rolle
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
aws iam create-role --role-name ec2-zeitplan-rolle --assume-role-policy-document file://trust.json
cat > rechte.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["ec2:StopInstances", "ec2:StartInstances"],
      "Resource": "arn:aws:ec2:eu-central-1:$KONTO:instance/$INSTANZ"
    }
  ]
}
EOF
aws iam put-role-policy --role-name ec2-zeitplan-rolle \
  --policy-name rechte --policy-document file://rechte.json
sleep 10

# 2. Ziele
for AKTION in stop start; do
cat > $AKTION.json <<EOF
{
  "Arn": "arn:aws:scheduler:::aws-sdk:ec2:${AKTION}Instances",
  "RoleArn": "arn:aws:iam::$KONTO:role/ec2-zeitplan-rolle",
  "Input": "{\"InstanceIds\": [\"$INSTANZ\"]}"
}
EOF
done

# 3. Zeitpläne
aws scheduler create-schedule --name ec2-stoppen \
  --schedule-expression "cron(0 19 ? * MON-FRI *)" \
  --schedule-expression-timezone Europe/Zurich \
  --flexible-time-window Mode=OFF --target file://stop.json
aws scheduler create-schedule --name ec2-starten \
  --schedule-expression "cron(0 7 ? * MON-FRI *)" \
  --schedule-expression-timezone Europe/Zurich \
  --flexible-time-window Mode=OFF --target file://start.json
```
Mehrere Instanzen: IDs mit Komma in `InstanceIds` und in der Policy ergänzen.

## Prüfen, ob es geht
Einmaliger Test in 2 Minuten. **Stoppt die Instanz wirklich.**
```bash
ZEIT=$(TZ=Europe/Zurich date -d '+2 minutes' +%Y-%m-%dT%H:%M:%S)
aws scheduler create-schedule --name ec2-stopp-test \
  --schedule-expression "at($ZEIT)" \
  --schedule-expression-timezone Europe/Zurich \
  --flexible-time-window Mode=OFF --action-after-completion DELETE \
  --target file://stop.json
sleep 240
aws ec2 describe-instances --instance-ids $INSTANZ \
  --query 'Reservations[0].Instances[0].State.Name'
```
Erwartet: `stopped` (kurz vorher `stopping`). Wieder starten: `aws ec2 start-instances --instance-ids $INSTANZ`.

## Typische Fehler
- Nichts passiert → Recht oder Instanz-ID in der Policy falsch. In CloudTrail nach `StopInstances` suchen.
- Startet und stoppt gleich wieder → Volume mit eigenem KMS Key, Rolle braucht `kms:CreateGrant` auf den Key.
- Instanz kommt nach dem Stopp neu → sie gehört zu einer Auto Scaling Group, dort Scheduled Actions nehmen.
- Falsche Stunde → Zeitzone fehlt, dann gilt UTC.
- Neue öffentliche IP nach dem Start → [Elastic IP](../ec2/elastic-ip-zuweisen.md) zuweisen.

## Aufräumen
```bash
aws scheduler delete-schedule --name ec2-stoppen
aws scheduler delete-schedule --name ec2-starten
aws iam delete-role-policy --role-name ec2-zeitplan-rolle --policy-name rechte
aws iam delete-role --role-name ec2-zeitplan-rolle
```

## Mehr dazu
- [AWS: Universal Targets im Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-targets-universal.html)
- [EC2 starten und stoppen nach Tag](../../Policy/ec2/ec2-start-stop-nach-tag.md)
