[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Webseite automatisch testen (Synthetics Canary)

**Dienst:** CloudWatch Synthetics, IAM, S3 · **Stichwörter:** canary, synthetics, webseite überwachen, heartbeat, uptime, SuccessPercent, selenium, create-canary, start-canary, erreichbarkeit

## Ziel
Der Canary `webseite-ok` öffnet alle 5 Minuten eine Webseite. Ist sie nicht erreichbar, kommt ein Alarm.

## Voraussetzungen
- Webseite, die von aussen erreichbar ist.
- SNS-Topic `app-alarm` mit bestätigtem Abo: [Topic mit E-Mail](../sns/topic-mit-email-abo.md).
- Jeder Lauf kostet. Nach dem Test stoppen.

## Schritte in der Konsole
1. CloudWatch → **Application Signals** → **Synthetics Canaries** → **Create Canary**.
2. **Use a blueprint** → **Heartbeat monitoring**.
3. **Name:** `webseite-ok`.
4. **Application or endpoint URL:** `https://www.example.com`.
5. **Schedule:** alle 5 Minuten.
6. **Access permissions:** neue Rolle erstellen lassen.
7. **Alarms:** einen Alarm hinzufügen und Topic `app-alarm` wählen.
8. **Create canary**. Steht er danach auf **Ready**: **Actions** → **Start**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
CANARY=webseite-ok
ROLLE=canary-webseite-rolle
BUCKET=firma-canary-$KONTO   # ohne Punkt im Namen
TOPIC_ARN=arn:aws:sns:$AWS_REGION:$KONTO:app-alarm

# 1. Bucket für Ergebnisse und Skript
aws s3api create-bucket --bucket $BUCKET \
  --create-bucket-configuration LocationConstraint=$AWS_REGION

# 2. Rolle
cat > trust-lambda.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{ "Effect": "Allow", "Principal": { "Service": "lambda.amazonaws.com" }, "Action": "sts:AssumeRole" }]
}
EOF
cat > canary-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:GetObject"],
      "Resource": "arn:aws:s3:::${BUCKET}/*"
    },
    {
      "Effect": "Allow",
      "Action": "s3:GetBucketLocation",
      "Resource": "arn:aws:s3:::${BUCKET}"
    },
    {
      "Effect": "Allow",
      "Action": ["logs:CreateLogGroup", "logs:CreateLogStream", "logs:PutLogEvents"],
      "Resource": "arn:aws:logs:${AWS_REGION}:${KONTO}:log-group:/aws/lambda/cwsyn-${CANARY}-*"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:ListAllMyBuckets", "xray:PutTraceSegments"],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": "cloudwatch:PutMetricData",
      "Resource": "*",
      "Condition": { "StringEquals": { "cloudwatch:namespace": "CloudWatchSynthetics" } }
    }
  ]
}
EOF
aws iam create-role --role-name $ROLLE --assume-role-policy-document file://trust-lambda.json
aws iam put-role-policy --role-name $ROLLE \
  --policy-name canary --policy-document file://canary-policy.json
sleep 10

# 3. Skript. Es muss im Zip im Ordner python/ liegen. URL und TEXT anpassen.
mkdir -p python
cat > python/webseite.py <<'EOF'
from aws_synthetics.selenium import synthetics_webdriver as webdriver

URL = "https://www.example.com"
TEXT = "Example Domain"


def handler(event, context):
    browser = webdriver.Chrome()
    browser.get(URL)
    browser.save_screenshot("seite.png")
    if TEXT not in browser.page_source:
        raise Exception("Text nicht gefunden: " + TEXT)
    return "ok"
EOF
zip -qr canary.zip python
aws s3 cp canary.zip s3://$BUCKET/code/canary.zip

# 4. Canary anlegen und starten
aws synthetics create-canary --name $CANARY \
  --code S3Bucket=$BUCKET,S3Key=code/canary.zip,Handler=webseite.handler \
  --artifact-s3-location s3://$BUCKET/ergebnisse \
  --execution-role-arn arn:aws:iam::$KONTO:role/$ROLLE \
  --schedule Expression="rate(5 minutes)" \
  --runtime-version syn-python-selenium-14.0
until [ "$(aws synthetics get-canary --name $CANARY \
  --query Canary.Status.State --output text)" = READY ]; do sleep 5; done
aws synthetics start-canary --name $CANARY

# 5. Alarm, wenn weniger als 100 % der Läufe klappen
aws cloudwatch put-metric-alarm --alarm-name webseite-nicht-ok \
  --namespace CloudWatchSynthetics --metric-name SuccessPercent \
  --dimensions Name=CanaryName,Value=$CANARY \
  --statistic Average --period 300 --evaluation-periods 1 \
  --threshold 100 --comparison-operator LessThanThreshold \
  --treat-missing-data notBreaching --alarm-actions $TOPIC_ARN
```
Runtime wird abgelehnt: aktuelle mit `aws synthetics describe-runtime-versions` suchen.

## Prüfen, ob es geht
```bash
aws synthetics get-canary-runs --name $CANARY \
  --query 'CanaryRuns[].Status.[State,StateReason]' --output table
```
Erwartet nach dem ersten Lauf: `PASSED`. Mail testen:
```bash
aws cloudwatch set-alarm-state --alarm-name webseite-nicht-ok \
  --state-value ALARM --state-reason Test
```

## Typische Fehler
- `until` hört nicht auf → Canary steht auf `ERROR`. Grund: `aws synthetics get-canary --name webseite-ok --query Canary.Status`.
- Skript nicht gefunden → im Zip fehlt der Ordner `python/` oder der Handler heisst nicht wie die Datei.
- `FAILED`, obwohl die Seite geht → Text stimmt nicht genau. Screenshot im Bucket ansehen.
- Interne Seite nicht erreichbar → beim Canary unter **VPC settings** VPC, Subnetze und Security Group setzen.

## Aufräumen
```bash
aws cloudwatch delete-alarms --alarm-names webseite-nicht-ok
aws synthetics stop-canary --name $CANARY
until [ "$(aws synthetics get-canary --name $CANARY \
  --query Canary.Status.State --output text)" = STOPPED ]; do sleep 5; done
aws synthetics delete-canary --name $CANARY --delete-lambda
for G in $(aws logs describe-log-groups --log-group-name-prefix /aws/lambda/cwsyn-$CANARY- \
  --query 'logGroups[].logGroupName' --output text); do
  aws logs delete-log-group --log-group-name $G
done
aws s3 rm s3://$BUCKET --recursive
aws s3api delete-bucket --bucket $BUCKET
aws iam delete-role-policy --role-name $ROLLE --policy-name canary
aws iam delete-role --role-name $ROLLE
```

## Mehr dazu
- AWS: [Canary anlegen](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Canaries_Create.html), [Rechte](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Canaries_CanaryPermissions.html), [Canary löschen](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/synthetics_canaries_deletion.html)
- [Alarm mit SNS](alarm-mit-sns.md)
