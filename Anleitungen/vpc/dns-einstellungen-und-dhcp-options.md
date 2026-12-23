[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# DNS-Einstellungen der VPC und DHCP Option Set

**Dienst:** VPC · **Stichwörter:** vpc, dns, enablednssupport, enablednshostnames, dns hostnames, dns resolution, dhcp, dhcp option set, domain-name, domain-name-servers, amazonprovideddns, resolv.conf, suchdomain, ntp, associate-dhcp-options

## Ziel
- DNS in der VPC ist eingeschaltet (nötig für Private Hosted Zones und Interface Endpoints).
- Alle Instanzen bekommen per DHCP die Suchdomain `firma.internal`. Dann genügt `db` statt `db.firma.internal`.

## Voraussetzungen
VPC `firma-vpc`: [Eigene VPC anlegen](eigene-vpc-mit-subnetzen-anlegen.md). Damit `db` auflöst, braucht es eine [Private Hosted Zone](../route53/hosted-zone-und-a-record.md) `firma.internal`.

## Schritte in der Konsole
1. VPC → **Your VPCs** → `firma-vpc` → **Actions** → **Edit VPC settings**.
2. **Enable DNS resolution** und **Enable DNS hostnames** ankreuzen → **Save**.
3. **DHCP option sets** → **Create DHCP options set** → Name `firma-dhcp`.
4. Domain name `firma.internal`, Domain name servers `AmazonProvidedDNS` → **Create DHCP options set**.
5. **Your VPCs** → `firma-vpc` → **Actions** → **Edit VPC settings** → DHCP options set `firma-dhcp` → **Save**.
6. Laufende Instanzen neu starten, damit sie die Werte sofort holen.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
VPC_ID=$(aws ec2 describe-vpcs --filters Name=tag:Name,Values=firma-vpc \
  --query 'Vpcs[0].VpcId' --output text)

# 1. DNS einschalten, pro Aufruf nur ein Attribut
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-support '{"Value":true}'
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames '{"Value":true}'

# 2. Bisheriges Option Set merken, fürs Aufräumen
ALT=$(aws ec2 describe-vpcs --vpc-ids $VPC_ID --query 'Vpcs[0].DhcpOptionsId' --output text)
echo $ALT

# 3. Neues Option Set anlegen und zuweisen
DHCP_ID=$(aws ec2 create-dhcp-options \
  --dhcp-configuration "Key=domain-name,Values=firma.internal" \
    "Key=domain-name-servers,Values=AmazonProvidedDNS" \
  --tag-specifications 'ResourceType=dhcp-options,Tags=[{Key=Name,Value=firma-dhcp}]' \
  --query DhcpOptions.DhcpOptionsId --output text)
aws ec2 associate-dhcp-options --dhcp-options-id $DHCP_ID --vpc-id $VPC_ID
```

Eigene DNS-Server statt Amazon DNS (z. B. Active Directory): `Values=10.0.11.10,10.0.12.10`. Nicht mit `AmazonProvidedDNS` mischen.

## Prüfen, ob es geht
```bash
aws ec2 describe-vpc-attribute --vpc-id $VPC_ID --attribute enableDnsSupport
aws ec2 describe-vpc-attribute --vpc-id $VPC_ID --attribute enableDnsHostnames
aws ec2 describe-vpcs --vpc-ids $VPC_ID --query 'Vpcs[0].DhcpOptionsId' --output text
```
Erwartet: zweimal `"Value": true` und die ID des neuen Option Sets.

Auf einer Linux-Instanz nach dem Neustart:
```bash
cat /etc/resolv.conf
```
Erwartet: `search firma.internal`. Gibt es den Record, löst auch `getent hosts db` auf.

## Typische Fehler
- Instanz hat noch die alten Werte → Übernahme dauert sonst bis zu einigen Stunden. Instanz neu starten.
- Option Set lässt sich nicht ändern → geht nie. Neues anlegen und zuweisen.
- Private Hosted Zone löst nicht auf → eines der beiden DNS-Attribute ist aus, oder das Option Set zeigt auf eigene DNS-Server.
- Gar kein DNS mehr → «No DHCP option set» gewählt oder DNS-Server im Option Set nicht erreichbar.
- Instanz hat keinen öffentlichen DNS-Namen → DNS hostnames ist aus (Standard bei eigenen VPCs).

## Aufräumen
```bash
aws ec2 associate-dhcp-options --dhcp-options-id $ALT --vpc-id $VPC_ID
aws ec2 delete-dhcp-options --dhcp-options-id $DHCP_ID
```
Zuerst das alte Set zuweisen. Ein benutztes Set lässt sich nicht löschen.

## Mehr dazu
- AWS: [DHCP Option Sets](https://docs.aws.amazon.com/vpc/latest/userguide/DHCPOptionSet.html)
- AWS: [DNS in der VPC](https://docs.aws.amazon.com/vpc/latest/userguide/AmazonDNS-concepts.html)
- [DNS löst nicht auf](../route53/fehlersuche-dns-loest-nicht-auf.md)
