[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Zwei VPCs mit VPC Peering verbinden

**Dienst:** VPC · **Stichwörter:** vpc peering, peering connection, pcx, zwei vpcs verbinden, accept, route table, peer vpc, cidr überlappung, nicht transitiv, security group peer, private ip

## Ziel

Instanzen in zwei VPCs im selben Konto und in derselben Region erreichen sich über private IP-Adressen.

## Voraussetzungen

- Zwei VPCs, deren CIDR-Blöcke sich **nicht überlappen**, z. B. `10.0.0.0/16` und `10.1.0.0/16`. Bau siehe [eigene-vpc-mit-subnetzen-anlegen.md](eigene-vpc-mit-subnetzen-anlegen.md).
- Die Route Tables beider Seiten sind bekannt (welche Subnetze sollen sich erreichen?).

Was laut AWS-Doku gilt (<https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html>, abgerufen am 04.12.2026):

- Überlappende CIDR-Blöcke: Peering geht nicht.
- Nicht transitiv: Sind A–B und A–C gepeert, kommt B trotzdem nicht zu C. Dafür braucht es ein eigenes Peering B–C.
- B kann das Internet Gateway, das NAT Gateway oder den S3 Gateway Endpoint von A nicht mitbenutzen.
- Jede Seite muss in ihren Route Tables selbst eine Route zur anderen VPC eintragen.
- In derselben Region kann eine Security Group auf eine Security Group der Peer-VPC verweisen.

## Schritte in der Konsole

1. VPC-Konsole, links **Peering connections**, **Create peering connection**.
2. Name `firma-peering`. VPC (Requester): die erste VPC. Account: **My account**, Region: **This Region**. VPC (Accepter): die zweite VPC. **Create peering connection**.
3. Die Verbindung wählen, **Actions**, **Accept request**. Status wird **Active**.
4. **Route tables**, Route Table(s) der ersten VPC: **Edit routes**, **Add route**, Destination `10.1.0.0/16`, Target **Peering Connection**, `pcx-...` wählen.
5. Route Table(s) der zweiten VPC: Destination `10.0.0.0/16`, Target dieselbe `pcx-...`.
6. Security Groups: auf beiden Seiten eingehend erlauben, was gebraucht wird, z. B. ICMP oder Port 443 aus dem CIDR der anderen VPC.

## Schritte mit der CLI

```bash
export AWS_REGION=eu-central-1
# VPC_A = 10.0.0.0/16, VPC_B = 10.1.0.0/16, RT_A und RT_B sind die betroffenen Route Tables

# 1. Peering anfragen
PCX_ID=$(aws ec2 create-vpc-peering-connection --vpc-id $VPC_A --peer-vpc-id $VPC_B \
  --tag-specifications 'ResourceType=vpc-peering-connection,Tags=[{Key=Name,Value=firma-peering}]' \
  --query VpcPeeringConnection.VpcPeeringConnectionId --output text)
aws ec2 wait vpc-peering-connection-exists --vpc-peering-connection-ids $PCX_ID

# 2. Annehmen (im selben Konto machst du das selbst)
aws ec2 accept-vpc-peering-connection --vpc-peering-connection-id $PCX_ID

# 3. Routen auf beiden Seiten
aws ec2 create-route --route-table-id $RT_A --destination-cidr-block 10.1.0.0/16 --vpc-peering-connection-id $PCX_ID
aws ec2 create-route --route-table-id $RT_B --destination-cidr-block 10.0.0.0/16 --vpc-peering-connection-id $PCX_ID

# 4. Beispiel Security Group auf Seite B: HTTPS aus VPC A
aws ec2 authorize-security-group-ingress --group-id $SG_B --protocol tcp --port 443 --cidr 10.0.0.0/16
```

Anderes Konto: `--peer-owner-id <konto-id>` beim Anfragen, angenommen wird dann im anderen Konto. Andere Region: `--peer-region <region>`. Annehmen muss immer die Seite der Accepter-VPC.

## Prüfen, ob es geht

```bash
aws ec2 describe-vpc-peering-connections --vpc-peering-connection-ids $PCX_ID \
  --query 'VpcPeeringConnections[].[Status.Code,RequesterVpcInfo.CidrBlock,AccepterVpcInfo.CidrBlock]' --output table
```
Erwartet: `active`, `10.0.0.0/16`, `10.1.0.0/16`.

```bash
aws ec2 describe-route-tables --route-table-ids $RT_A $RT_B \
  --query 'RouteTables[].Routes[?VpcPeeringConnectionId].[DestinationCidrBlock,VpcPeeringConnectionId,State]' --output table
```
Erwartet: je eine Route mit `pcx-...` und `active`.

Funktionstest von einer Instanz in A: `curl -k https://<private-ip-in-B>` oder `ping <private-ip-in-B>` (ICMP muss in der SG erlaubt sein).

## Typische Fehler

- Status bleibt `pending-acceptance` → Anfrage nie angenommen → **Accept request**.
- Peering lässt sich nicht anlegen oder steht auf `failed` → eine mögliche Ursache: CIDR-Blöcke überlappen. Statusmeldung lesen (`Status.Message`), bei Überlappung eine VPC mit anderem Bereich neu bauen.
- Peering `active`, aber kein Verkehr → Route nur auf einer Seite eingetragen → Routen auf beiden Seiten prüfen, und zwar in den Route Tables, die an den betroffenen Subnetzen hängen.
- Routen stimmen, trotzdem Timeout → Security Group oder NACL der Gegenseite blockiert.
- B will über A ins Internet oder zu C → geht nicht, Peering ist nicht transitiv und teilt keine Gateways.

## Aufräumen

1. Peering-Routen aus beiden Route Tables löschen.
2. Peering Connection löschen.

```bash
aws ec2 delete-route --route-table-id $RT_A --destination-cidr-block 10.1.0.0/16
aws ec2 delete-route --route-table-id $RT_B --destination-cidr-block 10.0.0.0/16
aws ec2 delete-vpc-peering-connection --vpc-peering-connection-id $PCX_ID
```

## Passende Policys

- [../../Policy/ec2/ec2-security-groups-in-einer-vpc.md](../../Policy/ec2/ec2-security-groups-in-einer-vpc.md)
