[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Resolver Endpoints: DNS zwischen VPC und Firmennetz

**Dienst:** Route 53 · **Stichwörter:** route53, resolver, vpc resolver, inbound endpoint, outbound endpoint, forwarding rule, hybrid dns, on-premises, firmennetz, vpn, weiterleitung, port 53, create-resolver-endpoint, create-resolver-rule

## Ziel
Firmennetz und VPC (AWS-Netz) fragen sich gegenseitig nach Namen.
- **Inbound:** Firma fragt AWS, z. B. `db.firma.internal`.
- **Outbound:** AWS fragt die Firma, z. B. `corp.example.com`.

Baue nur, was verlangt ist. **Kosten:** pro Stunde und IP, mindestens zwei IPs pro Endpoint.

## Voraussetzungen
- [VPC](../vpc/eigene-vpc-mit-subnetzen-anlegen.md) mit zwei privaten Subnetzen.
- Verbindung zum Firmennetz (VPN) oder zu einer zweiten VPC, die es spielt.

## Schritte in der Konsole
1. EC2 → **Security Groups** → **Create security group** → `resolver-sg`. Inbound **DNS (UDP)** und **DNS (TCP)** von `192.168.0.0/16`, Outbound offen lassen.

**Inbound**

2. Route 53 → **Inbound endpoints** → **Create inbound endpoint** → `inbound`, Category **Default**, `firma-vpc`, `resolver-sg`, **IPv4**.
3. Zwei IP-Adressen: je privates Subnetz eine, automatisch → **Create**.
4. Auf dem DNS-Server der Firma: `firma.internal` an diese zwei IPs weiterleiten.

**Outbound**

5. **Outbound endpoints** → **Create outbound endpoint** → `outbound`, sonst gleich → **Create**. Warten auf **Operational**.
6. **Rules** → **Create rule** → `corp`, Type **Forward**, Domain `corp.example.com`, VPC `firma-vpc`, Endpoint `outbound`.
7. Target IP `192.168.10.53` (DNS-Server der Firma), Port `53` → **Save**.

## Prüfen
- Inbound, im Firmennetz: `nslookup db.firma.internal` liefert die private IP.
- Outbound, auf einer Instanz: `getent hosts server1.corp.example.com` liefert die IP der Firma.

## Typische Fehler
- Timeout → Port 53 für **UDP und TCP** öffnen, auch auf der Firewall der Firma.
- Regel wirkt nicht → sie ist nicht mit der VPC verknüpft.
- Private Name fehlt → [Zone mit dieser VPC verknüpfen](private-hosted-zone-mehrere-vpcs.md).

## Aufräumen
Regel von der VPC lösen, Regel löschen, Endpoints löschen, dann `resolver-sg`.

## Mehr dazu
[Route 53 einfach erklärt](einfach-erklaert.md) · [AWS: Erste Schritte](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-getting-started.html)
