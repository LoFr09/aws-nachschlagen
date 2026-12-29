[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Eigene VPC mit öffentlichen und privaten Subnetzen über zwei AZ anlegen

**Dienst:** VPC · **Stichwörter:** vpc, eigene vpc, subnet, subnetz, public subnet, private subnet, internet gateway, igw, route table, routing, availability zone, az, dns hostnames, map public ip, 0.0.0.0/0

## Ziel
Eine VPC ist dein eigenes Netz in AWS. Darin baust du vier Subnetze (Teilnetze): zwei mit Internet, zwei ohne, verteilt auf zwei Availability Zones (getrennte Standorte, kurz AZ).

## Schritte in der Konsole
1. VPC → **Create VPC** → **VPC and more**.
2. Name `firma`, IPv4 CIDR (Adressbereich) `10.0.0.0/16`.
3. Availability Zones `2`, öffentliche Subnetze `2`, private Subnetze `2`.
4. **Customize subnets CIDR blocks** aufklappen: öffentlich `10.0.1.0/24`, `10.0.2.0/24`, privat `10.0.11.0/24`, `10.0.12.0/24`.
5. NAT gateways und VPC endpoints **None**, ausser verlangt.
6. **Enable DNS hostnames** und **Enable DNS resolution** angekreuzt lassen → **Create VPC**.
7. **Subnets** → öffentliches Subnetz → **Actions** → **Edit subnet settings** → **Enable auto-assign public IPv4 address** → **Save**. Beide öffentlichen.

Der Assistent vergibt eigene Namen. Hier heissen sie `firma-public-a`, `firma-rt-private` usw.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| private Subnetze brauchen Updates | danach [NAT Gateway](nat-gateway-fuer-private-subnetze.md) |
| nur Anzahl Hosts | [Grösse ablesen](aufgaben/subnetze-nach-anzahl-hosts.md) |
| «Default-VPC nicht verwenden» | stehen lassen, nicht löschen |

## Prüfen
1. VPC → Reiter **Resource map**: Öffentliche Subnetze führen zum Internet Gateway (Tor zum Internet), private nicht.
2. **Subnets**: In der Spalte **Availability Zone** stehen zwei verschiedene Zonen.

## Typische Fehler
- Öffentliche Instanz ohne Internet → öffentliche IP fehlt, Schritt 7.
- Privates Subnetz hat Internet → es hängt an der falschen Route Table (Wegweiser).
- CIDR-Konflikt → Subnetze überschneiden sich.

## Aufräumen
Zuerst den Inhalt löschen, dann **Actions** → **Delete VPC**.

## Mehr dazu
[VPC einfach erklärt](einfach-erklaert.md) · [VPC löschen](vpc-mit-cli-komplett-loeschen.md) · [AWS-Doku](https://docs.aws.amazon.com/vpc/latest/userguide/create-vpc.html)
