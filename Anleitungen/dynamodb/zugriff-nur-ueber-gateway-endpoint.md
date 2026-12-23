[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Tabelle nur über einen Gateway Endpoint erreichbar machen

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, gateway endpoint, vpc endpoint, privat, ohne nat, ohne internet, aws:SourceVpce, resource-based policy, ressourcenrichtlinie, route table, prefix list, put-resource-policy, explicit deny

## Ziel
Server im privaten Subnetz erreichen DynamoDB ohne Internet und NAT. Die Daten in `Bestellungen` sind **nur** über diesen Weg lesbar und schreibbar.

## Voraussetzungen
- VPC mit privatem Subnetz, DNS hostnames und DNS resolution an: [eigene-vpc-mit-subnetzen-anlegen.md](../vpc/eigene-vpc-mit-subnetzen-anlegen.md).
- Tabelle `Bestellungen` in derselben Region.
- EC2-Instanz im privaten Subnetz, Rolle mit [Zugriff auf die Tabelle](../../Policy/dynamodb/dynamodb-voll-eine-tabelle.md), Zugang über [Session Manager](../ssm/session-manager-statt-ssh.md). Ohne NAT braucht der eigene [SSM-Endpoints](../vpc/vpc-endpoints-s3-und-ssm.md), die laufend kosten.
- Der Gateway Endpoint ist kostenlos.

## Schritte in der Konsole
1. VPC → **Endpoints** → **Create endpoint**, Name `ddb-endpoint`.
2. **AWS services** → Filter **Type = Gateway** → `com.amazonaws.eu-central-1.dynamodb`.
3. VPC wählen → **private** Route Table ankreuzen.
4. Policy **Custom** → Endpoint-Policy unten einfügen, `$TABLE_ARN` durch deine ARN ersetzen → **Create endpoint**.
5. Endpoint-ID `vpce-…` kopieren.
6. DynamoDB → `Bestellungen` → Tab **Permissions** → **Create table policy** → Tabellen-Policy unten einfügen, `$TABLE_ARN` und `$VPCE_ID` ersetzen → **Create policy**.

## Schritte mit der CLI
```bash
VPC_ID=vpc-0abc1234567890def        # deine VPC
RTB_ID=rtb-0abc1234567890def        # private Route Table
TABLE_ARN=arn:aws:dynamodb:eu-central-1:111122223333:table/Bestellungen

# 1. Endpoint-Policy: durch den Endpoint nur diese Tabelle
cat > endpoint-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": "dynamodb:*",
      "Resource": ["$TABLE_ARN", "$TABLE_ARN/index/*"]
    }
  ]
}
EOF

# 2. Endpoint anlegen, die Route kommt automatisch in die Route Table
VPCE_ID=$(aws ec2 create-vpc-endpoint --vpc-id $VPC_ID \
  --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.eu-central-1.dynamodb \
  --route-table-ids $RTB_ID \
  --policy-document file://endpoint-policy.json \
  --query VpcEndpoint.VpcEndpointId --output text)

# 3. Tabellen-Policy: Daten nur über diesen Endpoint
cat > tabellen-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DatenNurUeberEndpoint",
      "Effect": "Deny",
      "Principal": "*",
      "Action": [
        "dynamodb:GetItem", "dynamodb:BatchGetItem", "dynamodb:Query", "dynamodb:Scan",
        "dynamodb:PutItem", "dynamodb:UpdateItem", "dynamodb:DeleteItem", "dynamodb:BatchWriteItem",
        "dynamodb:PartiQLSelect", "dynamodb:PartiQLInsert", "dynamodb:PartiQLUpdate", "dynamodb:PartiQLDelete"
      ],
      "Resource": ["$TABLE_ARN", "$TABLE_ARN/index/*"],
      "Condition": { "StringNotEquals": { "aws:SourceVpce": "$VPCE_ID" } }
    }
  ]
}
EOF
aws dynamodb put-resource-policy --resource-arn $TABLE_ARN --policy file://tabellen-policy.json
```
Gesperrt sind nur die Daten-Aktionen. So kannst du die Tabelle und die Policy weiter von aussen verwalten.

## Prüfen, ob es geht
```bash
# Auf der EC2-Instanz im privaten Subnetz: klappt
aws dynamodb scan --table-name Bestellungen --max-items 1 --region eu-central-1

# In CloudShell oder auf dem Laptop: AccessDeniedException ... explicit deny
aws dynamodb scan --table-name Bestellungen --max-items 1 --region eu-central-1

# Route vorhanden? erwartet: eine Zeile mit pl-... und vpce-...
aws ec2 describe-route-tables --route-table-ids $RTB_ID \
  --query 'RouteTables[0].Routes[].[DestinationPrefixListId,GatewayId]' --output text
```

## Typische Fehler
- Aufruf auf der EC2-Instanz hängt → falsche Route Table, oder die Security Group lässt ausgehend 443 nicht zu.
- `AccessDeniedException` auch über den Endpoint → Rolle hat kein Recht, oder die Endpoint-Policy nennt eine andere Tabelle.
- Items in der Konsole nicht mehr sichtbar → richtig so, die Konsole kommt nicht über den Endpoint.
- Policy wird abgelehnt → `dynamodb:*` im Deny sperrt dich selbst aus, nur Daten-Aktionen sperren.
- Zugriff aus einer anderen VPC oder über VPN geht nicht → Gateway Endpoints gelten nur in der eigenen VPC.

## Aufräumen
Zuerst die Policy, sonst kommt niemand mehr an die Daten.
```bash
aws dynamodb delete-resource-policy --resource-arn $TABLE_ARN
aws ec2 delete-vpc-endpoints --vpc-endpoint-ids $VPCE_ID
```

## Mehr dazu
- [AWS: Gateway Endpoint für DynamoDB](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-ddb.html)
- [AWS: Beispiele für Tabellen-Policys](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/rbac-examples.html)
- [VPC Endpoints für S3 und SSM](../vpc/vpc-endpoints-s3-und-ssm.md)
