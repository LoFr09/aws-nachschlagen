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
| Netz über zwei Zonen | [Eigenes Netz erstellen (VPC mit Subnetzen)](eigenes-netz-erstellen-vpc-mit-subnetzen.md) |
| Nur Anzahl Hosts gegeben | [Netz planen nach Anzahl Geräte](aufgaben/netz-planen-nach-anzahl-geraete.md) |
| Private Server brauchen Updates | [Internet für private Server (NAT Gateway)](internet-fuer-private-server-nat-gateway.md) |
| S3 ohne Internet | [S3 und AWS-Dienste ohne Internet (VPC Endpoints)](s3-und-aws-dienste-ohne-internet-vpc-endpoints.md) |
| Datenbank nur vom Webserver | [Nur der Webserver darf zur Datenbank (Security Group)](nur-der-webserver-darf-zur-datenbank-security-group.md) |
| Eine IP sperren | [Firewall für ein ganzes Subnetz (Network ACL)](firewall-fuer-ein-ganzes-subnetz-network-acl.md) |
| Zwei Netze verbinden | [Zwei Netze verbinden (Peering)](zwei-netze-verbinden-peering.md) |
| Viele Netze verbinden | [Mehrere Netze verbinden (Transit Gateway)](mehrere-netze-verbinden-transit-gateway.md) |
| Firmennetz verschlüsselt übers Internet | Site-to-Site VPN |
| IPv6, privat nur hinaus | [IPv6 im Netz einschalten](ipv6-im-netz-einschalten.md) |
| Verkehr aufzeichnen | [Netzverkehr aufschreiben (Flow Logs)](netzverkehr-aufschreiben-flow-logs.md) |
| Etwas ist nicht erreichbar | [Hilfe: Server ist nicht erreichbar](hilfe-server-ist-nicht-erreichbar.md) |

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
