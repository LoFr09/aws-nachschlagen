[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Resolver Endpoints: DNS zwischen VPC und Firmennetz

**Dienst:** Route 53 · **Stichwörter:** route53, resolver, vpc resolver, inbound endpoint, outbound endpoint, forwarding rule, hybrid dns, on-premises, firmennetz, vpn, weiterleitung, port 53, create-resolver-endpoint, create-resolver-rule

## Ziel
- **Inbound:** das Firmennetz (`192.168.0.0/16`) löst private Namen der VPC auf (`db.firma.internal`).
- **Outbound:** die VPC löst Namen des Firmennetzes auf (`corp.example.com`, DNS-Server `192.168.10.53`).

Nur anlegen, was die Aufgabe verlangt. **Kosten:** jede Netzwerkkarte eines Endpoints kostet pro Stunde, mindestens zwei pro Endpoint.

## Voraussetzungen
- VPC `firma-vpc` mit `firma-private-a` und `firma-private-b`: [Eigene VPC anlegen](../vpc/eigene-vpc-mit-subnetzen-anlegen.md).
- Verbindung zum Firmennetz (VPN, Direct Connect) oder zu einer zweiten VPC, die es spielt.

## Schritte in der Konsole
1. EC2 → **Security Groups** → **Create security group** → `resolver-sg` in `firma-vpc`. Inbound: **DNS (UDP)** und **DNS (TCP)** von `192.168.0.0/16`. Outbound offen lassen → **Create security group**.
2. Route 53 → **Inbound endpoints** → **Create inbound endpoint** → Name `inbound`, Category **Default**, `firma-vpc`, `resolver-sg`, Type **IPv4**.
3. Zwei IP-Adressen: `firma-private-a` und `firma-private-b`, IP automatisch → **Create**.
4. Route 53 → **Outbound endpoints** → **Create outbound endpoint** → gleiche Angaben, Name `outbound` → **Create**.
5. Warten, bis beide **Operational** sind.
6. **Rules** → **Create rule** → Name `corp`, Type **Forward**, Domain `corp.example.com`, VPC `firma-vpc`, Endpoint `outbound`, Target IP `192.168.10.53`, Port `53` → **Save**.
7. Auf dem DNS-Server im Firmennetz: Weiterleitung für `firma.internal` auf die beiden IPs des Inbound Endpoints.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
VPC_ID=$(aws ec2 describe-vpcs --filters Name=tag:Name,Values=firma-vpc \
  --query 'Vpcs[0].VpcId' --output text)
PRIV_A=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID Name=tag:Name,Values=firma-private-a \
  --query 'Subnets[0].SubnetId' --output text)
PRIV_B=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID Name=tag:Name,Values=firma-private-b \
  --query 'Subnets[0].SubnetId' --output text)

# 1. Security Group: DNS über UDP und TCP
SG_DNS=$(aws ec2 create-security-group --group-name resolver-sg --vpc-id $VPC_ID \
  --description "DNS aus dem Firmennetz" --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $SG_DNS --protocol udp --port 53 --cidr 192.168.0.0/16
aws ec2 authorize-security-group-ingress --group-id $SG_DNS --protocol tcp --port 53 --cidr 192.168.0.0/16

# 2. Endpoints
IN_ID=$(aws route53resolver create-resolver-endpoint --name inbound --direction INBOUND \
  --creator-request-id "in-$(date +%s)" --security-group-ids $SG_DNS \
  --ip-addresses SubnetId=$PRIV_A SubnetId=$PRIV_B --query ResolverEndpoint.Id --output text)
OUT_ID=$(aws route53resolver create-resolver-endpoint --name outbound --direction OUTBOUND \
  --creator-request-id "out-$(date +%s)" --security-group-ids $SG_DNS \
  --ip-addresses SubnetId=$PRIV_A SubnetId=$PRIV_B --query ResolverEndpoint.Id --output text)
for E in $IN_ID $OUT_ID; do
  until [ "$(aws route53resolver get-resolver-endpoint --resolver-endpoint-id $E \
    --query ResolverEndpoint.Status --output text)" = "OPERATIONAL" ]; do sleep 15; done
done

# 3. Regel für die Firmen-Domain, dann mit der VPC verknüpfen
RULE_ID=$(aws route53resolver create-resolver-rule --name corp --rule-type FORWARD \
  --creator-request-id "rule-$(date +%s)" --domain-name corp.example.com \
  --target-ips Ip=192.168.10.53,Port=53 --resolver-endpoint-id $OUT_ID \
  --query ResolverRule.Id --output text)
aws route53resolver associate-resolver-rule --resolver-rule-id $RULE_ID --vpc-id $VPC_ID --name corp

# 4. IPs des Inbound Endpoints für den DNS-Server im Firmennetz
aws route53resolver list-resolver-endpoint-ip-addresses --resolver-endpoint-id $IN_ID \
  --query 'IpAddresses[].Ip' --output text
```

## Prüfen, ob es geht
Inbound, von einem Rechner im Firmennetz (IP aus Schritt 4 einsetzen):
```bash
INBOUND_IP=10.0.11.40
dig +short @$INBOUND_IP db.firma.internal
```
Erwartet: die private IP aus der Private Hosted Zone.

Outbound, auf einer Instanz in der VPC:
```bash
dig +short server1.corp.example.com
```
Erwartet: die IP, die der DNS-Server im Firmennetz liefert.

## Typische Fehler
- Zeitüberschreitung → Port 53 muss für **UDP und TCP** offen sein, auch auf der Firewall im Firmennetz und auf dem Rückweg.
- Outbound-Regel wirkt nicht → sie ist nicht mit der VPC verknüpft.
- Endpoint lässt sich nicht anlegen → es braucht mindestens zwei IP-Adressen.
- Private Zone löst über Inbound nicht auf → die Zone ist nicht mit dieser VPC verknüpft: [Private Zone in mehreren VPCs](private-hosted-zone-mehrere-vpcs.md).

## Aufräumen
```bash
aws route53resolver disassociate-resolver-rule --vpc-id $VPC_ID --resolver-rule-id $RULE_ID
sleep 30
aws route53resolver delete-resolver-rule --resolver-rule-id $RULE_ID
for E in $IN_ID $OUT_ID; do
  aws route53resolver delete-resolver-endpoint --resolver-endpoint-id $E
  while aws route53resolver get-resolver-endpoint --resolver-endpoint-id $E > /dev/null 2>&1; do sleep 15; done
done
aws ec2 delete-security-group --group-id $SG_DNS
```

## Mehr dazu
- AWS: [Erste Schritte mit VPC Resolver](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-getting-started.html)
- AWS: [Regeln verwalten](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-rules-managing.html)
- [DNS-Einstellungen der VPC](../vpc/dns-einstellungen-und-dhcp-options.md)
