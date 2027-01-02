[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# VPC einfach erklärt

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
| Netz über zwei Zonen | [Netz erstellen](netz-erstellen.md) |
| Nur Anzahl Hosts gegeben | [Netz planen](aufgaben/netz-planen.md) |
| Private Server brauchen Updates | [NAT Gateway](nat-gateway.md) |
| S3 ohne Internet | [VPC Endpoints](vpc-endpoints.md) |
| Datenbank nur vom Webserver | [Datenbank Firewall](datenbank-firewall.md) |
| Eine IP sperren | [Network ACL](network-acl.md) |
| Zwei Netze verbinden | [Peering](peering.md) |
| Viele Netze verbinden | [Transit Gateway](transit-gateway.md) |
| Firmennetz verschlüsselt übers Internet | Site-to-Site VPN |
| IPv6, privat nur hinaus | [IPv6](ipv6.md) |
| Verkehr aufzeichnen | [Flow Logs](flow-logs.md) |
| Etwas ist nicht erreichbar | [Hilfe: Verbindung](hilfe-verbindung.md) |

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

---

**Dienst:** VPC · **Stichwörter:** vpc, netzwerk, einfach erklärt, überblick, subnetz, firewall, was nehme ich, vpn, unbekannte aufgabe
