[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# VPC Flow Logs in eine CloudWatch Log Group schreiben

**Dienst:** VPC · **Stichwörter:** flow logs, flow log, vpc flow logs, netzwerk-logs, cloudwatch logs, log group, reject, accept, traffic type, iam rolle, vpc-flow-logs.amazonaws.com, fehlersuche netzwerk

## Ziel

Die VPC protokolliert ihren Netzwerkverkehr (angenommen und abgelehnt) in die Log Group `firma-flowlogs`.

## Voraussetzungen

- Eigene VPC: [eigene-vpc-mit-subnetzen-anlegen.md](eigene-vpc-mit-subnetzen-anlegen.md).
- Eine IAM-Rolle, die `vpc-flow-logs.amazonaws.com` übernehmen darf und in Logs schreiben darf (Policy-Links unten). Ziel S3 statt CloudWatch Logs braucht keine Rolle.

## Schritte in der Konsole

Rolle:

1. IAM, **Roles**, **Create role**, Trusted entity type **Custom trust policy**. Trust Policy aus [trust-vpc-flow-logs.md](../../Policy/vertrauen/trust-vpc-flow-logs.md) einfügen.
2. Berechtigungen: eigene Policy aus [flow-logs-rolle.md](../../Policy/vpc/flow-logs-rolle.md) (vorher unter **Policies** anlegen oder als Inline-Policy). Name z. B. `firma-flowlogs-rolle`.

Log Group:

3. CloudWatch, **Log groups**, **Create log group**, Name `firma-flowlogs`.

Flow Log:

4. VPC-Konsole, **Your VPCs**, die VPC wählen, Reiter **Flow logs**, **Create flow log**.
5. Filter: **All** (oder was die Aufgabe verlangt, z. B. nur **Reject**).
6. Destination: an CloudWatch Logs senden. Log Group `firma-flowlogs` wählen.
7. IAM role: `firma-flowlogs-rolle`.
8. Log record format: Standard lassen, ausser die Aufgabe verlangt eigene Felder. **Create flow log**.

## Schritte mit der CLI

```bash
export AWS_REGION=eu-central-1
# VPC_ID aus der VPC-Anleitung

# 1. Trust Policy und Berechtigungen als Dateien
cat > flowlogs-trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Principal": { "Service": "vpc-flow-logs.amazonaws.com" }, "Action": "sts:AssumeRole" }
  ]
}
EOF
cat > flowlogs-rechte.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow",
      "Action": ["logs:CreateLogGroup","logs:CreateLogStream","logs:PutLogEvents","logs:DescribeLogGroups","logs:DescribeLogStreams"],
      "Resource": "*" }
  ]
}
EOF

# 2. Rolle anlegen und Rechte anhängen
ROLE_ARN=$(aws iam create-role --role-name firma-flowlogs-rolle \
  --assume-role-policy-document file://flowlogs-trust.json --query Role.Arn --output text)
aws iam put-role-policy --role-name firma-flowlogs-rolle --policy-name flowlogs-schreiben \
  --policy-document file://flowlogs-rechte.json

# 3. Log Group anlegen
aws logs create-log-group --log-group-name firma-flowlogs

# 4. Flow Log für die ganze VPC
FL_ID=$(aws ec2 create-flow-logs --resource-type VPC --resource-ids $VPC_ID \
  --traffic-type ALL --log-destination-type cloud-watch-logs --log-group-name firma-flowlogs \
  --deliver-logs-permission-arn $ROLE_ARN \
  --tag-specifications 'ResourceType=vpc-flow-log,Tags=[{Key=Name,Value=firma-flowlog}]' \
  --query 'FlowLogIds[0]' --output text)
echo $FL_ID
```

`--resource-type` kann auch `Subnet` oder `NetworkInterface` sein, wenn nur ein Subnetz oder eine Schnittstelle protokolliert werden soll. `--traffic-type` ist `ACCEPT`, `REJECT` oder `ALL`.

## Prüfen, ob es geht

```bash
aws ec2 describe-flow-logs --filter Name=resource-id,Values=$VPC_ID \
  --query 'FlowLogs[].[FlowLogId,FlowLogStatus,DeliverLogsStatus,LogGroupName,TrafficType]' --output table
```
Erwartet: `ACTIVE`, `SUCCESS`, `firma-flowlogs`, `ALL`. Achtung: bei `describe-flow-logs` heisst die Option `--filter`, nicht `--filters`.

Die ersten Einträge erscheinen nicht sofort, sondern erst nach einigen Minuten und nur, wenn Verkehr da ist (z. B. eine laufende Instanz):

```bash
aws logs describe-log-streams --log-group-name firma-flowlogs --query 'logStreams[].logStreamName'
aws logs tail firma-flowlogs --since 15m
```
Erwartet: mindestens ein Log Stream, Zeilen mit `ACCEPT` oder `REJECT`.

## Typische Fehler

- `DeliverLogsStatus` ist `FAILED` oder es kommen keine Logs → Trust Policy hat den falschen Principal (z. B. `ec2.amazonaws.com`) oder der Rolle fehlen die `logs:`-Rechte.
- Log Group bleibt leer → kein Verkehr in der VPC oder noch zu früh. Instanz starten, ein paar Minuten warten.
- Flow Log auf das falsche Objekt (z. B. nur ein Subnetz statt die VPC) → Aufgabe genau lesen. Ein Flow Log lässt sich nicht umhängen, nur löschen und neu anlegen.
- `--filters` bei `describe-flow-logs` → Fehlermeldung. Richtig ist `--filter`.

## Aufräumen

1. Flow Log löschen.
2. Log Group löschen.
3. Inline-Policy von der Rolle löschen, dann Rolle löschen.

```bash
aws ec2 delete-flow-logs --flow-log-ids $FL_ID
aws logs delete-log-group --log-group-name firma-flowlogs
aws iam delete-role-policy --role-name firma-flowlogs-rolle --policy-name flowlogs-schreiben
aws iam delete-role --role-name firma-flowlogs-rolle
```

## Passende Policys

- [../../Policy/vpc/flow-logs-rolle.md](../../Policy/vpc/flow-logs-rolle.md)
- [../../Policy/vertrauen/trust-vpc-flow-logs.md](../../Policy/vertrauen/trust-vpc-flow-logs.md)
- [../../Policy/cloudwatch/logs-lesen.md](../../Policy/cloudwatch/logs-lesen.md)
- [../../Policy/cloudwatch/logs-retention-setzen.md](../../Policy/cloudwatch/logs-retention-setzen.md)
