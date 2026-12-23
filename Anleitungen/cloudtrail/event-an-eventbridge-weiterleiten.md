[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Auf einen API-Aufruf sofort reagieren (EventBridge)

**Dienst:** CloudTrail, EventBridge, SNS · **Stichwörter:** AWS API Call via CloudTrail, event pattern, eventbridge regel, detail-type, eventName, sns, input transformer, security group, FailedInvocations

## Ziel
Öffnet jemand einen Port in einer Security Group, kommt eine Mail mit Name, Aktion und Gruppe.

## Voraussetzungen
Ein Trail läuft, sonst kommen keine Events an: [Trail für alle Regionen](trail-fuer-alle-regionen.md).

## Schritte in der Konsole
1. SNS → **Topics** → **Create topic** → **Standard**, Name `api-meldungen` → **Create topic**.
2. **Create subscription** → **Protocol** `Email`, deine Adresse → **Create subscription**. Link in der Mail anklicken.
3. EventBridge → **Event buses** → `default` → **Rules** → **Create rule** → **Advanced Builder**.
4. Name `sg-regel-geoeffnet`, **Rule with an event pattern** → **Next**.
5. **Custom pattern (JSON editor)** → Inhalt von `muster.json` (unten) einfügen → **Next**.
6. **AWS service** → **SNS topic** → `api-meldungen`. **Execution role:** **Create a new role for this specific resource**.
7. **Additional settings** → **Configure input transformer** und eintragen, dann **Next**:
   ```text
   Input path:
   {"wer":"$.detail.userIdentity.arn","was":"$.detail.eventName","ip":"$.detail.sourceIPAddress","gruppe":"$.detail.requestParameters.groupId"}
   Template:
   "<was> durch <wer> von <ip>, Gruppe <gruppe>"
   ```
8. **Next** → **Create rule**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
MAIL=alarm@example.com   # eigene Adresse

# 1. Topic und Abo. Danach Link in der Mail anklicken.
TOPIC_ARN=$(aws sns create-topic --name api-meldungen --query TopicArn --output text)
aws sns subscribe --topic-arn $TOPIC_ARN --protocol email --notification-endpoint $MAIL

# 2. Regel
cat > muster.json <<'EOF'
{
  "source": ["aws.ec2"],
  "detail-type": ["AWS API Call via CloudTrail"],
  "detail": {
    "eventSource": ["ec2.amazonaws.com"],
    "eventName": ["AuthorizeSecurityGroupIngress", "ModifySecurityGroupRules"]
  }
}
EOF
REGEL_ARN=$(aws events put-rule --name sg-regel-geoeffnet \
  --event-pattern file://muster.json --query RuleArn --output text)

# 3. EventBridge darf ins Topic schreiben
cat > topic-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EventBridgeDarfSenden",
      "Effect": "Allow",
      "Principal": { "Service": "events.amazonaws.com" },
      "Action": "sns:Publish",
      "Resource": "${TOPIC_ARN}",
      "Condition": { "ArnEquals": { "aws:SourceArn": "${REGEL_ARN}" } }
    }
  ]
}
EOF
aws sns set-topic-attributes --topic-arn $TOPIC_ARN \
  --attribute-name Policy --attribute-value file://topic-policy.json

# 4. Target mit lesbarer Nachricht
cat > targets.json <<EOF
[
  {
    "Id": "mail",
    "Arn": "${TOPIC_ARN}",
    "InputTransformer": {
      "InputPathsMap": {
        "wer": "\$.detail.userIdentity.arn",
        "was": "\$.detail.eventName",
        "ip": "\$.detail.sourceIPAddress",
        "gruppe": "\$.detail.requestParameters.groupId"
      },
      "InputTemplate": "\"<was> durch <wer> von <ip>, Gruppe <gruppe>\""
    }
  }
]
EOF
aws events put-targets --rule sg-regel-geoeffnet --targets file://targets.json
```

## Prüfen, ob es geht
```bash
VPC_ID=$(aws ec2 describe-vpcs --query 'Vpcs[0].VpcId' --output text)
SG_ID=$(aws ec2 create-security-group --group-name event-test \
  --description "Event testen" --vpc-id $VPC_ID --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $SG_ID \
  --protocol tcp --port 443 --cidr 203.0.113.0/24
aws ec2 delete-security-group --group-id $SG_ID
```
Erwartet: eine Mail mit `AuthorizeSecurityGroupIngress`, deinem Benutzer und der Gruppe.

## Typische Fehler
- Keine Mail → Abo nicht bestätigt oder Topic Policy fehlt (Metrik `FailedInvocations` der Regel ansehen).
- Regel feuert nie → kein Trail mit `IsLogging` = `true`.
- IAM-Aufrufe kommen nicht → IAM-Events stehen in `us-east-1`. Regel dort anlegen.
- Lesende Aufrufe (`Describe…`, `List…`) kommen nicht → Regel mit `--state ENABLED_WITH_ALL_CLOUDTRAIL_MANAGEMENT_EVENTS` anlegen.

## Aufräumen
```bash
aws events remove-targets --rule sg-regel-geoeffnet --ids mail
aws events delete-rule --name sg-regel-geoeffnet
aws sns delete-topic --topic-arn $TOPIC_ARN
```

## Mehr dazu
- AWS: [CloudTrail-Events in EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-service-event-cloudtrail.html)
- [Regel mit Event Pattern](../eventbridge/regel-mit-event-pattern.md)
- [Fehlersuche: Regel löst nicht aus](../eventbridge/fehlersuche-regel-loest-nicht-aus.md)
- [Policy: SNS-Topic für EventBridge](../../Policy/sqs-sns/sns-topic-policy-eventbridge.md)
