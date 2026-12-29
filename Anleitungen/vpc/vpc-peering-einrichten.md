[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Zwei VPCs mit VPC Peering verbinden

**Dienst:** VPC · **Stichwörter:** vpc peering, peering connection, pcx, zwei vpcs verbinden, accept, route table, peer vpc, cidr überlappung, nicht transitiv, security group peer, private ip

## Ziel
VPC Peering ist ein direktes Kabel zwischen zwei VPCs (eigenen Netzen). Instanzen erreichen sich über private IPs.

## Voraussetzungen
Zwei [VPCs](eigene-vpc-mit-subnetzen-anlegen.md), deren Bereiche sich **nicht** überschneiden, z. B. `10.0.0.0/16` und `10.1.0.0/16`.

## Schritte in der Konsole
1. VPC → **Peering connections** → **Create peering connection** → `firma-peering`.
2. Requester: erste VPC. **My account**, **This Region**. Accepter: zweite VPC → **Create peering connection**.
3. Verbindung wählen → **Actions** → **Accept request**. Sie wird **Active**.
4. **Route tables** → Tabelle der ersten VPC → **Edit routes** → `10.1.0.0/16`, Target **Peering Connection** → `pcx-…` → **Save changes**.
5. Tabelle der zweiten VPC → `10.0.0.0/16`, gleiche `pcx-…`.
6. Security Group (Firewall) der Zielinstanz: nötigen Port aus dem Bereich der anderen VPC erlauben. Für Ping: **All ICMP - IPv4**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| anderes Konto | **Another account** und Kontonummer. Dort annehmen |
| andere Region | **Another Region**. Dort annehmen |
| drei VPCs, alle verbunden | drei Peerings oder [Transit Gateway](transit-gateway-zwei-vpcs.md) |
| interne Namen | [Private Zone in mehreren VPCs](../route53/private-hosted-zone-mehrere-vpcs.md) |

## Prüfen
Auf einer Instanz der ersten VPC: `ping -c 3` mit der privaten IP aus der zweiten. Erwartet: 3 Antworten.

## Typische Fehler
- **Failed** → Oft überschneiden sich die Bereiche.
- **Active**, aber Timeout → Route fehlt auf einer Seite, oder die Security Group blockiert.
- B kommt über A nicht zu C oder ins Internet → das kann Peering nicht.

## Aufräumen
Routen auf beiden Seiten löschen, dann **Actions** → **Delete peering connection**.

## Mehr dazu
[VPC einfach erklärt](einfach-erklaert.md) · [AWS-Doku](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html)
