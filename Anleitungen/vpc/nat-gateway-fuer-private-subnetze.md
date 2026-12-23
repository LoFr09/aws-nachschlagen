[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# NAT Gateway für private Subnetze einrichten

**Dienst:** VPC · **Stichwörter:** nat gateway, nat, private subnet, privates subnetz, elastic ip, eip, route table, 0.0.0.0/0, ausgehend internet, outbound, ssm agent, dnf install, available

## Ziel

Instanzen in den privaten Subnetzen kommen nach aussen ins Internet (Updates, Pakete, AWS-APIs), sind aber von aussen nicht erreichbar.

## Voraussetzungen

VPC mit öffentlichen und privaten Subnetzen, Internet Gateway und eigener privater Route Table: [eigene-vpc-mit-subnetzen-anlegen.md](eigene-vpc-mit-subnetzen-anlegen.md).

Das NAT Gateway kommt in ein **öffentliches** Subnetz. Es kostet Geld pro Stunde, auch im Leerlauf. Ist laut Aufgabe kein NAT erlaubt, sind VPC Endpoints der Weg: [vpc-endpoints-s3-und-ssm.md](vpc-endpoints-s3-und-ssm.md).

## Schritte in der Konsole

1. VPC-Konsole, links **NAT gateways**, **Create NAT gateway**.
2. Name eintragen, z. B. `firma-nat-a`.
3. Subnet: das **öffentliche** Subnetz `10.0.1.0/24` wählen.
4. Connectivity type: **Public**.
5. Elastic IP: **Allocate Elastic IP** klicken.
6. **Create NAT gateway**.
7. Warten, bis der State **Available** ist. Vorher keine Instanzen in den privaten Subnetzen starten.
8. Links **Route tables**, die private Route Table wählen, Reiter **Routes**, **Edit routes**, **Add route**: Destination `0.0.0.0/0`, Target **NAT Gateway** und das neue NAT Gateway wählen. Speichern.
9. Reiter **Subnet associations** prüfen: beide privaten Subnetze sind verknüpft.

## Schritte mit der CLI

```bash
export AWS_REGION=eu-central-1
# Aus der VPC-Anleitung: VPC_ID, PUB_A, RT_PRIV

# 1. Elastic IP holen
EIP_ALLOC=$(aws ec2 allocate-address --domain vpc \
  --tag-specifications 'ResourceType=elastic-ip,Tags=[{Key=Name,Value=firma-nat-eip}]' \
  --query AllocationId --output text)

# 2. NAT Gateway im öffentlichen Subnetz anlegen
NAT_ID=$(aws ec2 create-nat-gateway --subnet-id $PUB_A --allocation-id $EIP_ALLOC \
  --tag-specifications 'ResourceType=natgateway,Tags=[{Key=Name,Value=firma-nat-a}]' \
  --query NatGateway.NatGatewayId --output text)

# 3. Warten, bis es Available ist (wichtig, siehe Typische Fehler)
aws ec2 wait nat-gateway-available --nat-gateway-ids $NAT_ID

# 4. Default-Route der privaten Route Table auf das NAT Gateway
aws ec2 create-route --route-table-id $RT_PRIV --destination-cidr-block 0.0.0.0/0 --nat-gateway-id $NAT_ID
```

Gibt es schon eine `0.0.0.0/0`-Route in der Tabelle, scheitert `create-route`. Dann `aws ec2 replace-route` mit denselben Optionen nehmen.

Hochverfügbar heisst: ein NAT Gateway pro AZ, und jede AZ bekommt eine eigene private Route Table, die auf das NAT Gateway in derselben AZ zeigt. Nur machen, wenn die Aufgabe es verlangt.

## Prüfen, ob es geht

```bash
aws ec2 describe-nat-gateways --nat-gateway-ids $NAT_ID \
  --query 'NatGateways[].[State,SubnetId,NatGatewayAddresses[0].PublicIp]' --output table
```
Erwartet: `available`, das öffentliche Subnetz, eine öffentliche IP.

```bash
aws ec2 describe-route-tables --route-table-ids $RT_PRIV \
  --query 'RouteTables[].Routes[].[DestinationCidrBlock,NatGatewayId,State]' --output table
```
Erwartet: `0.0.0.0/0` mit `nat-...` und `active`.

Auf einer Instanz im privaten Subnetz (über Session Manager): `curl -sI https://aws.amazon.com` liefert eine HTTP-Antwort, `sudo dnf install -y ...` läuft durch.

## Typische Fehler

- SSM Agent registriert sich nicht, Instanz fehlt in Fleet Manager → Instanz wurde gestartet, während das NAT Gateway noch `pending` war → Instanz neu starten (Reboot) und nach ein paar Minuten in Fleet Manager nachsehen. Erscheint sie nicht, Instanz ersetzen. User Data läuft nur beim ersten Boot und wird beim Reboot nicht wiederholt.
- Private Instanz kommt nicht raus, NAT ist `available` → NAT Gateway steht in einem privaten Subnetz (ohne IGW-Route) → NAT löschen und im öffentlichen Subnetz neu anlegen.
- Route fehlt → `0.0.0.0/0` zum NAT in der falschen Route Table eingetragen (z. B. in der öffentlichen) → Route Table über **Subnet associations** des privaten Subnetzes finden.
- NAT Gateway steht auf `failed` → eine mögliche Ursache: die Elastic IP ist schon mit einer anderen Ressource verknüpft → freie EIP nehmen. Die Fehlermeldung steht in der Konsole beim NAT Gateway.
- Kosten laufen weiter nach dem Löschen des NAT → Elastic IP nicht freigegeben.

## Aufräumen

1. Route `0.0.0.0/0` aus der privaten Route Table entfernen.
2. NAT Gateway löschen und warten, bis es `deleted` ist.
3. Elastic IP freigeben (geht erst, wenn das NAT weg ist).

```bash
aws ec2 delete-route --route-table-id $RT_PRIV --destination-cidr-block 0.0.0.0/0
aws ec2 delete-nat-gateway --nat-gateway-id $NAT_ID
aws ec2 wait nat-gateway-deleted --nat-gateway-ids $NAT_ID
aws ec2 release-address --allocation-id $EIP_ALLOC
```

## Passende Policys

- [../../Policy/ec2/ec2-ssm-session-manager.md](../../Policy/ec2/ec2-ssm-session-manager.md)
