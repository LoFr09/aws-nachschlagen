[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda-Funktion in eine VPC hängen

**Dienst:** Lambda, VPC · **Stichwörter:** lambda, vpc, private subnetze, security group, vpc-config, AWSLambdaVPCAccessExecutionRole, eni, rds aus lambda, nat gateway, internetzugriff, vpc endpoint, timeout

## Ziel
`report-schreiber` läuft in den privaten Subnetzen der eigenen VPC, damit sie private Ressourcen erreicht (z. B. eine RDS-Datenbank).

## Voraussetzungen
- Funktion existiert: [Funktion mit eigener Rolle erstellen](funktion-mit-eigener-rolle-erstellen.md).
- VPC `10.0.0.0/16` mit privaten Subnetzen `10.0.11.0/24` und `10.0.12.0/24` in zwei AZs: [Eigene VPC mit Subnetzen](../vpc/eigene-vpc-mit-subnetzen-anlegen.md).
- Wichtig: In der VPC hat die Funktion **kein Internet**, auch nicht in einem öffentlichen Subnetz. Für Internet braucht es ein NAT Gateway in der Route Table der privaten Subnetze. Für AWS-Dienste (S3, DynamoDB, Secrets Manager …) ohne NAT: VPC Endpoints.

## Schritte in der Konsole
1. Security Group für die Funktion anlegen: EC2 → Security Groups → **Create security group**, Name `report-schreiber-sg`, VPC wählen. Inbound leer lassen (niemand ruft die Funktion über das Netz an). Outbound bleibt offen.
2. In der Security Group des Ziels (z. B. Datenbank) Inbound erlauben: Port des Ziels, Quelle `report-schreiber-sg`.
3. Lambda → `report-schreiber` → **Configuration** → **VPC** → **Edit**.
4. VPC wählen, die zwei **privaten** Subnetze, Security Group `report-schreiber-sg` → **Save**.
5. Die Rolle braucht dafür Rechte auf Netzwerkschnittstellen. Hängt die Konsole sie nicht selbst an: Rolle in IAM öffnen und `AWSLambdaVPCAccessExecutionRole` anhängen.

## Schritte mit der CLI
```bash
FUNKTION=report-schreiber
ROLLE=report-schreiber-rolle

# 1. VPC und private Subnetze über den CIDR finden
VPC_ID=$(aws ec2 describe-vpcs --filters Name=cidr-block,Values=10.0.0.0/16 \
  --query 'Vpcs[0].VpcId' --output text)
SUBNET_A=$(aws ec2 describe-subnets \
  --filters Name=vpc-id,Values=$VPC_ID Name=cidr-block,Values=10.0.11.0/24 \
  --query 'Subnets[0].SubnetId' --output text)
SUBNET_B=$(aws ec2 describe-subnets \
  --filters Name=vpc-id,Values=$VPC_ID Name=cidr-block,Values=10.0.12.0/24 \
  --query 'Subnets[0].SubnetId' --output text)
echo $VPC_ID $SUBNET_A $SUBNET_B

# 2. Security Group für die Funktion
SG_ID=$(aws ec2 create-security-group \
  --group-name report-schreiber-sg \
  --description "Lambda report-schreiber" \
  --vpc-id $VPC_ID \
  --query GroupId --output text)

# 3. Rolle darf Netzwerkschnittstellen anlegen
aws iam attach-role-policy \
  --role-name $ROLLE \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaVPCAccessExecutionRole

# 4. Funktion in die VPC hängen
aws lambda update-function-configuration \
  --function-name $FUNKTION \
  --vpc-config SubnetIds=$SUBNET_A,$SUBNET_B,SecurityGroupIds=$SG_ID

# 5. Warten. Das Anlegen der Netzwerkschnittstelle kann einige Minuten dauern.
aws lambda wait function-updated-v2 --function-name $FUNKTION
```

Ziel freigeben, z. B. eine PostgreSQL-Datenbank mit Security Group `$DB_SG_ID`:
```bash
aws ec2 authorize-security-group-ingress \
  --group-id $DB_SG_ID \
  --protocol tcp --port 5432 \
  --source-group $SG_ID
```

## Prüfen, ob es geht
```bash
aws lambda get-function-configuration --function-name report-schreiber \
  --query '{VPC:VpcConfig.VpcId,Subnetze:VpcConfig.SubnetIds,SG:VpcConfig.SecurityGroupIds,Stand:LastUpdateStatus}'
```
Erwartet: deine VPC-ID, die zwei privaten Subnetze, `report-schreiber-sg`, `Successful`. Danach Testaufruf: [Test-Event und Logs prüfen](test-event-und-logs-pruefen.md).

## Typische Fehler
- `The provided execution role does not have permissions to call CreateNetworkInterface on EC2` → `AWSLambdaVPCAccessExecutionRole` fehlt an der Rolle.
- `Task timed out` beim Zugriff auf S3, DynamoDB, Secrets Manager oder Internet → in der VPC gibt es keinen Weg nach aussen → NAT Gateway oder passenden VPC Endpoint einrichten.
- Timeout beim Verbinden zur Datenbank → Inbound-Regel in der Security Group der Datenbank fehlt oder zeigt auf die falsche Quelle.
- Funktion in öffentliche Subnetze gehängt in der Hoffnung auf Internet → bringt nichts, Lambda bekommt dort keine öffentliche IP.
- Rolle gelöscht, bevor die VPC-Konfiguration entfernt war → Lambda kann die Netzwerkschnittstelle nicht mehr löschen, Subnetz und Security Group lassen sich dann nicht löschen.

## Aufräumen
```bash
# 1. Funktion aus der VPC lösen (leere Listen)
aws lambda update-function-configuration --function-name report-schreiber \
  --vpc-config SubnetIds=[],SecurityGroupIds=[]
aws lambda wait function-updated-v2 --function-name report-schreiber
# 2. Erst wenn die Netzwerkschnittstellen weg sind: Security Group löschen
aws ec2 delete-security-group --group-id $SG_ID
```
Reihenfolge: VPC-Konfiguration entfernen (oder Funktion löschen), dann Security Group, erst danach die Rolle. Das Entfernen der Netzwerkschnittstellen kann bis zu 20 Minuten dauern. Solange schlägt `delete-security-group` mit `DependencyViolation` fehl.

## Passende Policys
- [Lambda in VPC](../../Policy/lambda/lambda-vpc.md)
- [Interface Endpoint Policy](../../Policy/vpc/interface-endpoint-policy.md)
- [S3 Gateway Endpoint Policy](../../Policy/vpc/s3-gateway-endpoint-policy.md)
- [Lambda liest Secret](../../Policy/lambda/lambda-secrets.md)
