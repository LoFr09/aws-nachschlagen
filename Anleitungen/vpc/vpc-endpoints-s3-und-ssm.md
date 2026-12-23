[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# VPC Endpoints: Gateway Endpoint für S3 und Interface Endpoints für Session Manager

**Dienst:** VPC · **Stichwörter:** vpc endpoint, gateway endpoint, interface endpoint, privatelink, s3 endpoint, ssm, ssmmessages, ec2messages, session manager, private dns, ohne internet, kein nat, endpoint sg, port 443

## Ziel

Instanzen in privaten Subnetzen ohne Internet Gateway und ohne NAT erreichen S3 und lassen sich über Session Manager bedienen.

## Voraussetzungen

- VPC mit privaten Subnetzen und eigener privater Route Table: [eigene-vpc-mit-subnetzen-anlegen.md](eigene-vpc-mit-subnetzen-anlegen.md).
- **DNS hostnames** und **DNS resolution** der VPC sind an. Ohne beides geht Private DNS bei Interface Endpoints nicht.
- Die Instanz hat ein Instance Profile mit den Rechten für Session Manager (z. B. die AWS managed Policy `AmazonSSMManagedInstanceCore`), siehe Policy-Links unten.

Zwei Arten:

| | Gateway Endpoint | Interface Endpoint |
|---|---|---|
| Für | S3 und DynamoDB | fast alle anderen Dienste (ssm, secretsmanager, logs, ...) |
| Wie | Eintrag in der Route Table | Netzwerkschnittstelle mit privater IP im Subnetz |
| Braucht | Route Tables | Subnetze, Security Group, Private DNS |

Denk in einer Liste: «Was braucht die Instanz von AWS?» Pro Dienst ein Endpoint. Für Session Manager: `ssm`, `ssmmessages` und `ec2messages`. Dazu je nach Aufgabe z. B. `secretsmanager`, `logs`, `kms`.

Quelle: <https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-create-vpc.html> (abgerufen am 04.12.2026). Dort steht: Ab SSM Agent 3.3.40.0 nutzt der Agent `ssmmessages` statt `ec2messages`, wenn verfügbar. Die Doku listet `ec2messages` trotzdem weiter, also alle drei anlegen. Die Endpoint-SG muss laut derselben Seite eingehend 443 aus dem privaten Subnetz der Instanz erlauben.

## Schritte in der Konsole

Security Group für die Interface Endpoints:

1. **Security Groups**, **Create security group**, Name `firma-vpce-sg`, eigene VPC.
2. Inbound rule: Type **HTTPS** (443), Source `10.0.0.0/16` (oder die Security Group der Instanzen).

S3 Gateway Endpoint:

3. VPC-Konsole, links **Endpoints**, **Create endpoint**.
4. Name `firma-s3-endpoint`. Bei den Services nach `s3` filtern und `com.amazonaws.eu-central-1.s3` mit Type **Gateway** wählen.
5. VPC wählen, dann die **private Route Table** ankreuzen.
6. Policy: **Full access** oder eigene Policy (siehe Policy-Links). **Create endpoint**.

Interface Endpoints für Session Manager, dreimal wiederholen für `ssm`, `ssmmessages`, `ec2messages`:

7. **Create endpoint**, Name z. B. `firma-ssm-endpoint`.
8. Service `com.amazonaws.eu-central-1.ssm` (Type **Interface**).
9. VPC wählen. Bei den zusätzlichen Einstellungen die Option für den privaten DNS-Namen angekreuzt lassen.
10. Subnetze: in jeder AZ das private Subnetz.
11. Security group: `firma-vpce-sg`. **Create endpoint**.
12. Warten, bis der Status **Available** ist.

## Schritte mit der CLI

```bash
export AWS_REGION=eu-central-1
# VPC_ID, PRIV_A, PRIV_B, RT_PRIV aus der VPC-Anleitung

# 1. Security Group für die Interface Endpoints: 443 aus der VPC
VPCE_SG=$(aws ec2 create-security-group --group-name firma-vpce-sg \
  --description "HTTPS zu den VPC Endpoints" --vpc-id $VPC_ID --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $VPCE_SG --protocol tcp --port 443 --cidr 10.0.0.0/16

# 2. S3 Gateway Endpoint an der privaten Route Table
S3_VPCE=$(aws ec2 create-vpc-endpoint --vpc-id $VPC_ID --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.eu-central-1.s3 --route-table-ids $RT_PRIV \
  --tag-specifications 'ResourceType=vpc-endpoint,Tags=[{Key=Name,Value=firma-s3-endpoint}]' \
  --query VpcEndpoint.VpcEndpointId --output text)

# 3. Interface Endpoints für Session Manager
for svc in ssm ssmmessages ec2messages; do
  aws ec2 create-vpc-endpoint --vpc-id $VPC_ID --vpc-endpoint-type Interface \
    --service-name com.amazonaws.eu-central-1.$svc \
    --subnet-ids $PRIV_A $PRIV_B --security-group-ids $VPCE_SG --private-dns-enabled \
    --tag-specifications "ResourceType=vpc-endpoint,Tags=[{Key=Name,Value=firma-$svc-endpoint}]" \
    --query VpcEndpoint.VpcEndpointId --output text
done

# Optional mit Endpoint Policy (Datei aus Policy/vpc/), nur beim S3-Endpoint:
# aws ec2 create-vpc-endpoint ... --policy-document file://s3-endpoint-policy.json
```

## Prüfen, ob es geht

```bash
aws ec2 describe-vpc-endpoints --filters Name=vpc-id,Values=$VPC_ID \
  --query 'VpcEndpoints[].[ServiceName,VpcEndpointType,State,PrivateDnsEnabled]' --output table
```
Erwartet: vier Zeilen, alle `available`, die drei Interface Endpoints mit `True`.

```bash
# Gateway Endpoint erscheint als Route mit Prefix List
aws ec2 describe-route-tables --route-table-ids $RT_PRIV \
  --query 'RouteTables[0].Routes[].[DestinationPrefixListId,GatewayId]' --output table
```
Erwartet: eine Zeile `pl-...` mit `vpce-...`.

```bash
# Instanz bei Systems Manager angemeldet?
aws ssm describe-instance-information --query 'InstanceInformationList[].[InstanceId,PingStatus]' --output table
```
Erwartet: die Instanz mit `Online`. Dann in der EC2-Konsole **Connect**, Reiter **Session Manager**, **Connect**.

Auf der Instanz: `aws s3 ls s3://firma-reports --region eu-central-1` listet den Bucket ohne Internet.

## Typische Fehler

- Instanz erscheint nicht in Session Manager → nur `ssm` angelegt, `ssmmessages` oder `ec2messages` fehlen → alle drei anlegen.
- Endpoints da, Instanz trotzdem nicht `Online` → Endpoint-SG erlaubt 443 nicht aus dem Subnetz der Instanz → Inbound 443 aus dem VPC-CIDR oder der Instanz-SG.
- Instanz wurde gestartet, bevor alle Endpoints `available` waren, und erscheint nicht → Instanz neu starten (Reboot), dann erneut prüfen.
- Private DNS lässt sich nicht einschalten → DNS hostnames oder DNS resolution der VPC aus.
- S3-Zugriff hängt (Timeout) → Gateway Endpoint an der falschen Route Table (z. B. an der öffentlichen) → private Route Table zuordnen.
- `aws s3` auf der Instanz geht zu einem Bucket in einer anderen Region → ein S3 Gateway Endpoint gilt nur für S3 in derselben Region.
- `AccessDenied` trotz Endpoint → Endpoint Policy oder Instanzrolle erlaubt die Aktion nicht.
- Instanz ohne Instance Profile → Session Manager findet sie nie, egal wie die Endpoints stehen.

## Aufräumen

Endpoints kosten pro Stunde und pro AZ, solange sie existieren.

1. Endpoints löschen.
2. Endpoint-Security-Group löschen (geht erst, wenn die Endpoints weg sind).

```bash
IDS=$(aws ec2 describe-vpc-endpoints --filters Name=vpc-id,Values=$VPC_ID --query 'VpcEndpoints[].VpcEndpointId' --output text)
aws ec2 delete-vpc-endpoints --vpc-endpoint-ids $IDS
aws ec2 delete-security-group --group-id $VPCE_SG
```

## Passende Policys

- [../../Policy/vpc/s3-gateway-endpoint-policy.md](../../Policy/vpc/s3-gateway-endpoint-policy.md)
- [../../Policy/vpc/interface-endpoint-policy.md](../../Policy/vpc/interface-endpoint-policy.md)
- [../../Policy/s3/s3-bucket-policy-nur-vpc-endpoint.md](../../Policy/s3/s3-bucket-policy-nur-vpc-endpoint.md)
- [../../Policy/ec2/ec2-ssm-session-manager.md](../../Policy/ec2/ec2-ssm-session-manager.md)
- [../../Policy/ec2/ssm-session-manager-benutzer.md](../../Policy/ec2/ssm-session-manager-benutzer.md)

