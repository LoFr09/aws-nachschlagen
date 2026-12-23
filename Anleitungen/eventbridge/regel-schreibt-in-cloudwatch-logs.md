[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Regel schreibt Events in CloudWatch Logs

**Dienst:** EventBridge, CloudWatch Logs · **Stichwörter:** eventbridge, cloudwatch logs, log group, events mitschreiben, debug, put-resource-policy, resource policy, /aws/events, ec2 state change, events ansehen

## Ziel
Alle EC2-Events landen in der Log Group `/aws/events/ec2`. So siehst du, wie ein Event genau aussieht.

## Voraussetzungen
Keine.

## Schritte in der Konsole
1. **EventBridge → Event buses → default → Rules → Create rule → Advanced Builder**.
2. Name `ec2-in-logs`, **Rule with an event pattern** → **Next**.
3. **Custom pattern (JSON editor)**, Inhalt von `pattern.json` (unten) einfügen → **Next**.
4. **AWS service → CloudWatch log group**, Name `/aws/events/ec2` → **Next** bis **Create rule**.

Die Konsole legt Log Group und Rechte an.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)

# 1. Log Group
aws logs create-log-group --log-group-name /aws/events/ec2
aws logs put-retention-policy --log-group-name /aws/events/ec2 --retention-in-days 7

# 2. EventBridge darf schreiben (geht nur so, nicht mit einer Rolle)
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

# 3. Regel
cat > pattern.json <<'EOF'
{
  "source": ["aws.ec2"]
}
EOF
aws events put-rule --name ec2-in-logs --event-pattern file://pattern.json
aws events put-targets --rule ec2-in-logs \
  --targets "Id"="1","Arn"="arn:aws:logs:eu-central-1:$KONTO:log-group:/aws/events/ec2"
```
Andere Dienste: `source` ändern, z. B. `aws.s3` oder `aws.ecs`.

## Prüfen, ob es geht
Eine Testinstanz starten oder stoppen, dann:
```bash
aws logs tail /aws/events/ec2 --since 10m
```
Erwartet: Zeilen mit `EC2 Instance State-change Notification` und `"state":"running"` oder `"stopped"`.

## Typische Fehler
- Log Group bleibt leer → Resource Policy fehlt oder ihre ARN passt nicht zum Namen der Log Group.
- `RoleArn` gesetzt, trotzdem leer → Rollen zählen bei diesem Ziel nicht, Resource Policy nehmen.
- `LimitExceededException` bei der Policy → höchstens zehn pro Region, bestehende mit `aws logs describe-resource-policies` suchen und erweitern.
- Nichts von S3 → am Bucket zuerst [EventBridge einschalten](s3-events-ueber-eventbridge.md).

## Aufräumen
```bash
aws events remove-targets --rule ec2-in-logs --ids 1
aws events delete-rule --name ec2-in-logs
aws logs delete-resource-policy --policy-name eventbridge-in-logs
aws logs delete-log-group --log-group-name /aws/events/ec2
```

## Mehr dazu
- [AWS: Rechte für CloudWatch Logs als Ziel](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-use-resource-based.html)
- [AWS: EC2-Events](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-instance-state-changes.html)
- [Regel löst nicht aus](fehlersuche-regel-loest-nicht-aus.md)
