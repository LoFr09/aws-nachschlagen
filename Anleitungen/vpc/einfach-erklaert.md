[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler)

# VPC einfach erklärt

**Dienst:** VPC · **Stichwörter:** vpc, netzwerk, einfach erklärt, überblick, subnetz, firewall, was nehme ich, vpn, unbekannte aufgabe

## Ziel
Eine VPC ist wie ein eigenes Haus mit Zimmern. Du bestimmst, welche Türen offen sind.

## Wörter
| Wort | Heisst |
|---|---|
| Subnetz | ein Zimmer, liegt in einer Zone |
| CIDR | Adressbereich, z. B. `10.0.0.0/16` |
| Internet Gateway | Haustür zum Internet |
| Route Table | Wegweiser für ein Subnetz |
| NAT Gateway | Tür, die nur nach aussen aufgeht |
| Security Group | Türsteher einer Instanz |
| Network ACL | Türsteher eines ganzen Subnetzes |

## Was nehme ich?
| In der Aufgabe steht | Nimm |
|---|---|
| Netz über zwei Zonen | [Eigene VPC](eigene-vpc-mit-subnetzen-anlegen.md) |
| Nur Anzahl Hosts gegeben | [Subnetz-Grösse](aufgaben/subnetze-nach-anzahl-hosts.md) |
| Private Server brauchen Updates | [NAT Gateway](nat-gateway-fuer-private-subnetze.md) |
| S3 ohne Internet | [Endpoint](vpc-endpoints-s3-und-ssm.md) |
| Datenbank nur vom Webserver | [Security Group](security-groups-mit-sg-referenz.md) |
| Eine IP sperren | [Network ACL](network-acl-anlegen.md) |
| Zwei Netze verbinden | [Peering](vpc-peering-einrichten.md) |
| Viele Netze verbinden | [Transit Gateway](transit-gateway-zwei-vpcs.md) |
| Firmennetz verschlüsselt übers Internet | Site-to-Site VPN |
| IPv6, privat nur hinaus | [Egress-only Gateway](ipv6-aktivieren-mit-egress-only-gateway.md) |
| Verkehr aufzeichnen | [Flow Logs](flow-logs-aktivieren.md) |
| Etwas ist nicht erreichbar | [Fehlersuche](fehlersuche-instanz-nicht-erreichbar.md) |

## Neue Aufgabe? So gehst du vor
1. Zeichne: Wer spricht mit wem, auf welchem Port?
2. Entscheide pro Teil: öffentlich oder privat?
3. Baue in dieser Reihenfolge: VPC, Subnetze, Gateway, Routen, Security Groups, Instanzen.

## Prüfen
VPC → **Resource map**: Nur öffentliche Subnetze führen zum Internet Gateway.

## Typische Fehler
- Öffentliches Subnetz ohne Internet → Route **und** öffentliche IP prüfen.
- Timeout → meist Security Group.
- Hohe Kosten → NAT Gateway und Interface Endpoints löschen.
