[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Network ACL für ein Subnetz anlegen

**Dienst:** VPC · **Stichwörter:** network acl, nacl, acl, subnetz firewall, stateless, ephemeral ports, rule number, deny, allow, inbound, outbound, 1024-65535, ip sperren

## Ziel

Ein Subnetz bekommt eine eigene Network ACL mit festen Regeln, z. B. HTTP und HTTPS erlaubt, ein Adressbereich gesperrt.

## Voraussetzungen

Eigene VPC mit Subnetzen: [eigene-vpc-mit-subnetzen-anlegen.md](eigene-vpc-mit-subnetzen-anlegen.md).

Unterschied zur Security Group:

| | Security Group | Network ACL |
|---|---|---|
| Gilt für | Netzwerkschnittstelle (Instanz, ALB, RDS) | ganzes Subnetz |
| Zustand | stateful, Antwort automatisch erlaubt | stateless, Rückweg braucht eigene Regel |
| Regeln | nur Allow | Allow und Deny |
| Reihenfolge | alle Regeln zusammen | nach Rule number, kleinste zuerst, erste passende gewinnt |

Die Default-NACL einer VPC erlaubt alles. Eine **neu angelegte** NACL lehnt alles ab, bis du Regeln einträgst.

## Schritte in der Konsole

1. VPC-Konsole, links **Network ACLs**, **Create network ACL**. Name `firma-public-nacl`, VPC wählen, erstellen.
2. NACL wählen, Reiter **Inbound rules**, **Edit inbound rules**:
   - Rule 90: Type **All traffic**, Source `203.0.113.0/24`, **Deny** (nur wenn ein Bereich gesperrt werden soll; kleinere Nummer als die Allow-Regeln)
   - Rule 100: **HTTP (80)**, Source `0.0.0.0/0`, **Allow**
   - Rule 110: **HTTPS (443)**, Source `0.0.0.0/0`, **Allow**
   - Rule 120: **Custom TCP**, Port range `1024-65535`, Source `0.0.0.0/0`, **Allow** (Antworten auf Verbindungen, die die Instanz selbst aufbaut, z. B. `dnf install`)
3. Reiter **Outbound rules**, **Edit outbound rules**:
   - Rule 100: **HTTP (80)**, Destination `0.0.0.0/0`, **Allow**
   - Rule 110: **HTTPS (443)**, Destination `0.0.0.0/0`, **Allow**
   - Rule 120: **Custom TCP**, Port range `1024-65535`, Destination `0.0.0.0/0`, **Allow** (Antworten an die Clients)
4. Reiter **Subnet associations**, **Edit subnet associations**, die öffentlichen Subnetze ankreuzen, speichern. Ein Subnetz hat immer genau eine NACL. Die alte Verknüpfung wird dabei ersetzt.

## Schritte mit der CLI

```bash
export AWS_REGION=eu-central-1
# VPC_ID, PUB_A aus der VPC-Anleitung

# 1. NACL anlegen
NACL_ID=$(aws ec2 create-network-acl --vpc-id $VPC_ID \
  --tag-specifications 'ResourceType=network-acl,Tags=[{Key=Name,Value=firma-public-nacl}]' \
  --query NetworkAcl.NetworkAclId --output text)

# 2. Eingehend. Protokoll als Nummer: 6 = TCP, 17 = UDP, -1 = alle
aws ec2 create-network-acl-entry --network-acl-id $NACL_ID --ingress --rule-number 90  --protocol -1 --cidr-block 203.0.113.0/24 --rule-action deny
aws ec2 create-network-acl-entry --network-acl-id $NACL_ID --ingress --rule-number 100 --protocol 6 --port-range From=80,To=80 --cidr-block 0.0.0.0/0 --rule-action allow
aws ec2 create-network-acl-entry --network-acl-id $NACL_ID --ingress --rule-number 110 --protocol 6 --port-range From=443,To=443 --cidr-block 0.0.0.0/0 --rule-action allow
aws ec2 create-network-acl-entry --network-acl-id $NACL_ID --ingress --rule-number 120 --protocol 6 --port-range From=1024,To=65535 --cidr-block 0.0.0.0/0 --rule-action allow

# 3. Ausgehend
aws ec2 create-network-acl-entry --network-acl-id $NACL_ID --egress --rule-number 100 --protocol 6 --port-range From=80,To=80 --cidr-block 0.0.0.0/0 --rule-action allow
aws ec2 create-network-acl-entry --network-acl-id $NACL_ID --egress --rule-number 110 --protocol 6 --port-range From=443,To=443 --cidr-block 0.0.0.0/0 --rule-action allow
aws ec2 create-network-acl-entry --network-acl-id $NACL_ID --egress --rule-number 120 --protocol 6 --port-range From=1024,To=65535 --cidr-block 0.0.0.0/0 --rule-action allow

# 4. Subnetz umhängen: zuerst die aktuelle Verknüpfung (zur alten NACL) suchen, dann ersetzen
ASSOC_ID=$(aws ec2 describe-network-acls --filters Name=association.subnet-id,Values=$PUB_A \
  --query "NetworkAcls[0].Associations[?SubnetId=='$PUB_A'].NetworkAclAssociationId" --output text)
aws ec2 replace-network-acl-association --association-id $ASSOC_ID --network-acl-id $NACL_ID
```

Für das zweite öffentliche Subnetz Schritt 4 mit `$PUB_B` wiederholen.

## Prüfen, ob es geht

```bash
aws ec2 describe-network-acls --network-acl-ids $NACL_ID \
  --query 'NetworkAcls[0].{Subnetze:Associations[].SubnetId,Regeln:Entries[].[Egress,RuleNumber,Protocol,PortRange.From,PortRange.To,CidrBlock,RuleAction]}'
```
Erwartet: beide öffentlichen Subnetze, die Regeln oben, dazu je eine Regel `32767` deny (die feste Schlussregel `*`).

Funktionstest: Webserver im Subnetz von aussen mit `curl -I http://<öffentliche-ip>` aufrufen. Antwort heisst: NACL lässt durch.

## Typische Fehler

- Nach dem Umhängen geht gar nichts mehr → neue NACL ohne Regeln oder ohne Rückweg → Outbound-Regel für Ports `1024-65535` fehlt.
- Instanz kann nicht mehr `dnf install` → Inbound-Regel für `1024-65535` fehlt, die Antworten der Paketserver kommen nicht rein.
- Deny-Regel wirkt nicht → ihre Rule number ist grösser als die passende Allow-Regel → Deny-Regel mit kleinerer Nummer anlegen.
- Interface Endpoints oder NAT gehen nicht mehr → NACL im Subnetz des Endpoints bzw. NAT sperrt 443 oder die Antwortports.
- `--protocol tcp` statt Nummer → laut CLI-Hilfe ist das Feld eine Protokollnummer; mit `6` bist du auf der sicheren Seite.

## Aufräumen

1. Subnetze wieder der Default-NACL zuordnen (gleicher Befehl wie oben, mit der ID der Default-NACL; die findest du mit `--filters Name=default,Values=true`).
2. NACL löschen. Eine NACL mit verknüpften Subnetzen lässt sich nicht löschen.

```bash
DEF_NACL=$(aws ec2 describe-network-acls --filters Name=vpc-id,Values=$VPC_ID Name=default,Values=true \
  --query 'NetworkAcls[0].NetworkAclId' --output text)
ASSOC_ID=$(aws ec2 describe-network-acls --filters Name=association.subnet-id,Values=$PUB_A \
  --query "NetworkAcls[0].Associations[?SubnetId=='$PUB_A'].NetworkAclAssociationId" --output text)
aws ec2 replace-network-acl-association --association-id $ASSOC_ID --network-acl-id $DEF_NACL
aws ec2 delete-network-acl --network-acl-id $NACL_ID
```

## Passende Policys

- [../../Policy/ec2/ec2-security-groups-in-einer-vpc.md](../../Policy/ec2/ec2-security-groups-in-einer-vpc.md)
