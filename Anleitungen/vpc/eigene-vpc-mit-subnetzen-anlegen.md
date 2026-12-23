[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Eigene VPC mit öffentlichen und privaten Subnetzen über zwei AZ anlegen

**Dienst:** VPC · **Stichwörter:** vpc, eigene vpc, subnet, subnetz, public subnet, private subnet, internet gateway, igw, route table, routing, availability zone, az, dns hostnames, map public ip, 0.0.0.0/0

## Ziel

Eine VPC `10.0.0.0/16` mit zwei öffentlichen Subnetzen (`10.0.1.0/24`, `10.0.2.0/24`) und zwei privaten Subnetzen (`10.0.11.0/24`, `10.0.12.0/24`) in zwei Availability Zones. Die öffentlichen Subnetze gehen über ein Internet Gateway ins Internet, die privaten nicht.

## Voraussetzungen

Keine. Die Default-VPC bleibt stehen, auch wenn die Aufgabe sagt, sie nicht zu benutzen. «Nicht verwenden» heisst nicht «löschen».

Brauchen die privaten Subnetze Internet nach aussen, danach [nat-gateway-fuer-private-subnetze.md](nat-gateway-fuer-private-subnetze.md).

## Schritte in der Konsole

Schnellster Weg ist der Assistent, der alles auf einmal baut.

1. VPC-Konsole öffnen, **Create VPC**.
2. **VPC and more** wählen (nicht «VPC only»).
3. Name-Tag eintragen, z. B. `firma`. Der Assistent hängt ihn an alle Ressourcen.
4. IPv4 CIDR: `10.0.0.0/16`.
5. Anzahl Availability Zones: 2. Anzahl öffentliche Subnetze: 2, private Subnetze: 2.
6. Die CIDR-Blöcke der Subnetze aufklappen und auf `10.0.1.0/24`, `10.0.2.0/24`, `10.0.11.0/24`, `10.0.12.0/24` setzen, wenn die Aufgabe feste Werte verlangt.
7. NAT gateways: «None», ausser die Aufgabe verlangt einen (sonst Kosten).
8. VPC endpoints: «None», ausser ein S3-Gateway-Endpoint ist verlangt.
9. DNS-Optionen: **Enable DNS hostnames** und **Enable DNS resolution** angekreuzt lassen.
10. **Create VPC**. Am Ende zeigt der Assistent alle erstellten Ressourcen.
11. Bei den öffentlichen Subnetzen die automatische öffentliche IP einschalten: **Subnets**, Subnetz wählen, **Actions**, **Edit subnet settings**, **Enable auto-assign public IPv4 address** ankreuzen, speichern. Für beide öffentlichen Subnetze.

Danach in **Subnets** die Spalte **Availability Zone** ansehen. Die Namen der Subnetze beweisen nichts, nur diese Spalte zählt.

## Schritte mit der CLI

```bash
export AWS_REGION=eu-central-1

# 1. VPC anlegen
VPC_ID=$(aws ec2 create-vpc --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=firma-vpc}]' \
  --query Vpc.VpcId --output text)
aws ec2 wait vpc-available --vpc-ids $VPC_ID

# 2. DNS einschalten (zwei getrennte Aufrufe, ein Attribut pro Aufruf)
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-support '{"Value":true}'
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames '{"Value":true}'

# 3. Subnetze: je ein öffentliches und ein privates pro AZ
PUB_A=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.1.0/24 --availability-zone eu-central-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=firma-public-a}]' \
  --query Subnet.SubnetId --output text)
PUB_B=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.2.0/24 --availability-zone eu-central-1b \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=firma-public-b}]' \
  --query Subnet.SubnetId --output text)
PRIV_A=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.11.0/24 --availability-zone eu-central-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=firma-private-a}]' \
  --query Subnet.SubnetId --output text)
PRIV_B=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.12.0/24 --availability-zone eu-central-1b \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=firma-private-b}]' \
  --query Subnet.SubnetId --output text)

# 4. Öffentliche Subnetze vergeben automatisch eine öffentliche IP
aws ec2 modify-subnet-attribute --subnet-id $PUB_A --map-public-ip-on-launch
aws ec2 modify-subnet-attribute --subnet-id $PUB_B --map-public-ip-on-launch

# 5. Internet Gateway anlegen und an die VPC hängen
IGW_ID=$(aws ec2 create-internet-gateway \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=firma-igw}]' \
  --query InternetGateway.InternetGatewayId --output text)
aws ec2 attach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID

# 6. Öffentliche Route Table mit Default-Route zum IGW
RT_PUB=$(aws ec2 create-route-table --vpc-id $VPC_ID \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=firma-rt-public}]' \
  --query RouteTable.RouteTableId --output text)
aws ec2 create-route --route-table-id $RT_PUB --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID
aws ec2 associate-route-table --route-table-id $RT_PUB --subnet-id $PUB_A
aws ec2 associate-route-table --route-table-id $RT_PUB --subnet-id $PUB_B

# 7. Private Route Table (nur lokale Route, NAT kommt später dazu)
RT_PRIV=$(aws ec2 create-route-table --vpc-id $VPC_ID \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=firma-rt-private}]' \
  --query RouteTable.RouteTableId --output text)
aws ec2 associate-route-table --route-table-id $RT_PRIV --subnet-id $PRIV_A
aws ec2 associate-route-table --route-table-id $RT_PRIV --subnet-id $PRIV_B

# IDs merken, falls die Shell zugeht
echo "VPC_ID=$VPC_ID PUB_A=$PUB_A PUB_B=$PUB_B PRIV_A=$PRIV_A PRIV_B=$PRIV_B IGW_ID=$IGW_ID RT_PUB=$RT_PUB RT_PRIV=$RT_PRIV"
```

Die privaten Subnetze explizit an eine eigene Route Table hängen. Ohne Verknüpfung landen sie in der Main Route Table, und man sieht nicht auf einen Blick, welche Tabelle für sie gilt.

## Prüfen, ob es geht

```bash
# Subnetze mit AZ, CIDR und automatischer öffentlicher IP
aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID \
  --query 'Subnets[].[Tags[?Key==`Name`]|[0].Value,AvailabilityZone,CidrBlock,MapPublicIpOnLaunch]' --output table
```
Erwartet: zwei Subnetze in `eu-central-1a`, zwei in `eu-central-1b`, `True` nur bei den öffentlichen.

```bash
# Routen und Verknüpfungen
aws ec2 describe-route-tables --filters Name=vpc-id,Values=$VPC_ID \
  --query 'RouteTables[].{RT:RouteTableId,Subnetze:Associations[].SubnetId,Routen:Routes[].[DestinationCidrBlock,GatewayId,NatGatewayId]}'
```
Erwartet: die öffentliche Tabelle hat `0.0.0.0/0` auf `igw-...` und die beiden öffentlichen Subnetze. Die private hat nur `10.0.0.0/16` auf `local` und die beiden privaten Subnetze.

```bash
# DNS-Einstellungen
aws ec2 describe-vpc-attribute --vpc-id $VPC_ID --attribute enableDnsHostnames
```
Erwartet: `"Value": true`.

In der Konsole: VPC wählen, Reiter **Resource map**. Dort sieht man Subnetze, Route Tables und Gateways mit ihren Verbindungen.

## Typische Fehler

- Instanz im öffentlichen Subnetz hat kein Internet → keine öffentliche IP, weil «auto-assign public IPv4» aus ist → Subnetz-Einstellung setzen oder beim Start der Instanz die öffentliche IP einschalten. Ein IGW allein genügt nicht.
- Privates Subnetz kommt trotzdem ins Internet → es hängt an der öffentlichen Route Table oder die Main Route Table hat die IGW-Route → private Subnetze explizit an die private Route Table hängen.
- Zwei Subnetze in derselben AZ → AZ beim Anlegen vergessen, AWS hat irgendeine gewählt → Spalte **Availability Zone** prüfen, falsches Subnetz löschen und neu anlegen (die AZ lässt sich nachträglich nicht ändern).
- `create-subnet` meldet einen CIDR-Konflikt → Bereich überlappt mit einem schon vorhandenen Subnetz oder liegt ausserhalb von `10.0.0.0/16`.
- Interface Endpoints mit Private DNS lassen sich nicht anlegen → DNS hostnames oder DNS resolution der VPC sind aus.
- `modify-vpc-attribute` mit beiden DNS-Optionen in einem Aufruf scheitert → pro Aufruf nur ein Attribut.

## Aufräumen

In dieser Reihenfolge, sonst meldet AWS `DependencyViolation`:

1. Alles, was in den Subnetzen läuft: Instanzen, Load Balancer, NAT Gateways, Endpoints, RDS.
2. Route-Table-Verknüpfungen lösen und eigene Route Tables löschen (die Main Route Table geht mit der VPC weg).
3. Internet Gateway von der VPC lösen, dann löschen.
4. Subnetze löschen.
5. Eigene Security Groups löschen (die `default`-SG geht mit der VPC weg).
6. VPC löschen.

In der Konsole löscht **Actions**, **Delete VPC** viele dieser Teile in einem Schritt mit. Laufende Instanzen musst du vorher selbst beenden.

```bash
aws ec2 delete-route-table --route-table-id $RT_PUB     # vorher Verknüpfungen lösen: disassociate-route-table --association-id ...
aws ec2 delete-route-table --route-table-id $RT_PRIV
aws ec2 detach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID
aws ec2 delete-internet-gateway --internet-gateway-id $IGW_ID
for s in $PUB_A $PUB_B $PRIV_A $PRIV_B; do aws ec2 delete-subnet --subnet-id $s; done
aws ec2 delete-vpc --vpc-id $VPC_ID
```

## Passende Policys

- [../../Policy/ec2/ec2-security-groups-in-einer-vpc.md](../../Policy/ec2/ec2-security-groups-in-einer-vpc.md)
- [../../Policy/iam/nur-eine-region.md](../../Policy/iam/nur-eine-region.md)
