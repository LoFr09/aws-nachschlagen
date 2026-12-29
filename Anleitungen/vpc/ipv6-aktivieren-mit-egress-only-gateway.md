[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# IPv6 in der VPC einschalten, privat mit Egress-only Internet Gateway

**Dienst:** VPC · **Stichwörter:** vpc, ipv6, dual stack, egress-only internet gateway, eigw, ::/0, /56, /64, ipv6 cidr, privates subnetz ipv6, create-egress-only-internet-gateway, associate-vpc-cidr-block, there are existing ipv6 routes

## Ziel
IPv6 sind die langen IP-Adressen. Das öffentliche Subnetz wird damit erreichbar. Das private kommt nur hinaus, dank Egress-only Internet Gateway (Tor nur nach aussen).

## Voraussetzungen
Eine [VPC mit Subnetzen](eigene-vpc-mit-subnetzen-anlegen.md).

## Schritte in der Konsole
1. VPC → **Your VPCs** → `firma-vpc` → **Actions** → **Edit CIDRs** → **Add new IPv6 CIDR** → **Amazon-provided IPv6 CIDR block** → **Select CIDR** → **Close**.
2. **Subnets** → `firma-public-a` → **Actions** → **Edit IPv6 CIDRs** → **Add IPv6 CIDR** → ein `/64`-Block → **Save**.
3. Dasselbe für `firma-private-a`, anderer Block.
4. Bei beiden: **Actions** → **Edit subnet settings** → **Enable auto-assign IPv6 address** → **Save**.
5. **Egress-only internet gateways** → **Create egress only internet gateway** → `firma-vpc`.
6. **Route tables** → `firma-rt-public` → **Edit routes** → **Add route** → `::/0`, **Internet Gateway** → **Save changes**.
7. `firma-rt-private` → ebenso `::/0`, aber **Egress Only Internet Gateway**.
8. Security Group des Webservers → **Edit inbound rules** → **HTTP**, Source `::/0` → **Save rules**.
9. Bestehende Instanz: EC2 → **Actions** → **Networking** → **Manage IP addresses** → bei IPv6 **Assign new IP address** → **Save**.

`::/0` heisst «alle IPv6-Adressen».

## Prüfen
Neue private Instanz, unter **User data**:
```bash
#!/bin/bash
echo "IPV6-TEST: $(curl -6 -s -m 20 -o /dev/null -w '%{http_code}' https://www.google.com)" > /dev/console
```
Danach **Actions** → **Monitor and troubleshoot** → **Get system log**. Erwartet: `IPV6-TEST: 200`. Bei `000` geht nichts.

## Typische Fehler
- `There are existing ipv6 routes…` → alte `::/0`-Route im privaten Subnetz löschen.
- Seite lädt nicht über IPv6 → `0.0.0.0/0` gilt nur für IPv4. `::/0` auch in der Network ACL erlauben.

## Aufräumen
Testinstanz, `::/0`-Routen und Egress-only Gateway löschen.

## Mehr dazu
[VPC einfach erklärt](einfach-erklaert.md) · [AWS-Doku](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-migrate-ipv6-add.html)
