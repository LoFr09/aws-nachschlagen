[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# DNS-Abfragen protokollieren (Query Logging)

**Dienst:** Route 53 · **Stichwörter:** route53, query logging, dns log, abfragen protokollieren, cloudwatch logs, us-east-1, resource policy, resolver query logging, vpc dns log, insufficientcloudwatchlogsresourcepolicy, create-query-logging-config

## Ziel
Zwei verschiedene Funktionen, je nach Aufgabe:
- **A: Öffentliche Zone.** Wer fragt aus dem Internet nach `example.com`? Log Group in `us-east-1`.
- **B: VPC.** Welche Namen fragen die Instanzen einer VPC ab? Log Group in der Region der VPC.

## Voraussetzungen
A: öffentliche [Hosted Zone](hosted-zone-und-a-record.md), die Anfragen bekommt. B: eine VPC mit einer Instanz.

## Schritte in der Konsole
A: Öffentliche Zone
1. Route 53 → **Hosted zones** → `example.com` → **Hosted zone details** → **Configure query logging**.
2. Log Group: **Create log group** → `/aws/route53/example.com`.
3. Erscheint ein Hinweis zu Rechten: **Grant permissions**.
4. **Create**.

B: VPC
1. Route 53 → Menü **Resolver** → **Query logging** → Region der VPC wählen.
2. **Configure query logging** → Name `vpc-dns-log`.
3. Ziel **CloudWatch Logs log group** → neue Gruppe `/aws/vendedlogs/route53resolver/firma`.
4. VPC hinzufügen → **Configure query logging**.

## Schritte mit der CLI
A: Öffentliche Zone
```bash
KONTO=$(aws sts get-caller-identity --query Account --output text)
ZONE_ID=$(aws route53 list-hosted-zones-by-name --dns-name example.com \
  --query 'HostedZones[0].Id' --output text)
ZONE_ID=${ZONE_ID##*/}

# 1. Log Group, zwingend in us-east-1
aws logs create-log-group --log-group-name /aws/route53/example.com --region us-east-1
aws logs put-retention-policy --log-group-name /aws/route53/example.com \
  --retention-in-days 30 --region us-east-1

# 2. Route 53 darf in diese Gruppen schreiben
cat > r53-logs.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "Route53LogsToCloudWatchLogs",
    "Effect": "Allow",
    "Principal": { "Service": "route53.amazonaws.com" },
    "Action": [ "logs:CreateLogStream", "logs:PutLogEvents" ],
    "Resource": "arn:aws:logs:us-east-1:$KONTO:log-group:/aws/route53/*",
    "Condition": { "StringEquals": { "aws:SourceAccount": "$KONTO" } }
  }]
}
EOF
aws logs put-resource-policy --policy-name route53-query-logs \
  --policy-document file://r53-logs.json --region us-east-1

# 3. Logging einschalten
QL_ID=$(aws route53 create-query-logging-config --hosted-zone-id $ZONE_ID \
  --cloud-watch-logs-log-group-arn arn:aws:logs:us-east-1:$KONTO:log-group:/aws/route53/example.com \
  --query QueryLoggingConfig.Id --output text)
```

B: VPC
```bash
export AWS_REGION=eu-central-1
VPC_ID=vpc-0123456789abcdef0    # deine VPC
LG=/aws/vendedlogs/route53resolver/firma
aws logs create-log-group --log-group-name $LG
aws logs put-retention-policy --log-group-name $LG --retention-in-days 30

RQL_ID=$(aws route53resolver create-resolver-query-log-config --name vpc-dns-log \
  --creator-request-id "rql-$(date +%s)" \
  --destination-arn "arn:aws:logs:eu-central-1:111122223333:log-group:$LG:*" \
  --query ResolverQueryLogConfig.Id --output text)
aws route53resolver associate-resolver-query-log-config \
  --resolver-query-log-config-id $RQL_ID --resource-id $VPC_ID
```
Die Rechte auf die Log Group setzt AWS bei B selbst. Dein Benutzer braucht dafür `logs:CreateLogDelivery`, `logs:PutResourcePolicy`, `logs:DescribeResourcePolicies` und `logs:DescribeLogGroups`.

## Prüfen, ob es geht
A:
```bash
NS=$(aws route53 get-hosted-zone --id $ZONE_ID --query 'DelegationSet.NameServers[0]' --output text)
dig +short @$NS www.example.com
aws logs tail /aws/route53/example.com --since 15m --region us-east-1
```
Erwartet: nach einigen Minuten Zeilen wie `1.0 … www.example.com A NOERROR UDP …`.

B: auf der Instanz `dig example.org` ausführen, dann:
```bash
aws logs tail $LG --since 15m
```
Erwartet: JSON-Zeilen mit `query_name`, `srcaddr` und `rcode`.

## Typische Fehler
- `InsufficientCloudWatchLogsResourcePolicy` → Resource Policy fehlt, liegt in der falschen Region, oder ihr `Resource` passt nicht auf den Namen der Log Group.
- `NoSuchCloudWatchLogsLogGroup` → Log Group für A liegt nicht in `us-east-1`.
- Es fehlen Abfragen → normal. Antworten aus dem Cache erreichen Route 53 nicht und werden nicht protokolliert.
- Private Zone lässt sich bei A nicht wählen → A geht nur mit öffentlichen Zonen. Für private Namen B nehmen.

## Aufräumen
A:
```bash
aws route53 delete-query-logging-config --id $QL_ID
aws logs delete-resource-policy --policy-name route53-query-logs --region us-east-1
aws logs delete-log-group --log-group-name /aws/route53/example.com --region us-east-1
```
B:
```bash
aws route53resolver disassociate-resolver-query-log-config \
  --resolver-query-log-config-id $RQL_ID --resource-id $VPC_ID
sleep 60
aws route53resolver delete-resolver-query-log-config --resolver-query-log-config-id $RQL_ID
aws logs delete-log-group --log-group-name $LG
```

## Mehr dazu
- AWS: [Öffentliche DNS-Abfragen protokollieren](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/query-logs.html)
- AWS: [Resolver Query Logging](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-query-logging-configurations-managing.html)
- [Logs Insights](../cloudwatch/logs-insights-abfrage.md)
