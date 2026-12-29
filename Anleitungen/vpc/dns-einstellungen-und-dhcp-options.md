[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# DNS-Einstellungen der VPC und DHCP Option Set

**Dienst:** VPC · **Stichwörter:** vpc, dns, enablednssupport, enablednshostnames, dns hostnames, dns resolution, dhcp, dhcp option set, domain-name, domain-name-servers, amazonprovideddns, resolv.conf, suchdomain, ntp, associate-dhcp-options

## Ziel
DNS macht aus Namen IP-Adressen. Hier schaltest du es in der VPC ein. Mit einem DHCP Option Set (Netz-Einstellungen für alle Instanzen) genügt danach `db` statt `db.firma.internal`.

## Voraussetzungen
Eine [eigene VPC](eigene-vpc-mit-subnetzen-anlegen.md). Damit `db` eine Antwort gibt, braucht es die [Private Hosted Zone](../route53/hosted-zone-und-a-record.md) `firma.internal`.

## Schritte in der Konsole
**DNS einschalten**
1. VPC → **Your VPCs** → `firma-vpc` → **Actions** → **Edit VPC settings**.
2. **Enable DNS resolution** und **Enable DNS hostnames** ankreuzen → **Save**.

**Eigenes Option Set, nur wenn verlangt**

3. **DHCP option sets** → **Create DHCP options set** → Name `firma-dhcp`.
4. Domain name `firma.internal`, Domain name servers `AmazonProvidedDNS` → **Create DHCP options set**.
5. **Your VPCs** → `firma-vpc` → **Actions** → **Edit VPC settings**. Altes Set notieren.
6. DHCP options set `firma-dhcp` → **Save**.
7. Laufende Instanzen neu starten.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| eigener DNS-Server, z. B. Active Directory | Domain name servers `10.0.11.10,10.0.12.10`, nicht mit `AmazonProvidedDNS` mischen |
| Private Hosted Zone oder Interface Endpoint | nur Schritte 1 und 2 |

## Prüfen
Auf einer Linux-Instanz:
```bash
cat /etc/resolv.conf
```
Erwartet: `search firma.internal`.

## Typische Fehler
- Alte Werte auf der Instanz → neu starten. Sonst dauert es bis zu einigen Stunden.
- Option Set lässt sich nicht ändern → neues anlegen und zuweisen.
- Private Zone gibt keine Antwort → eine DNS-Einstellung ist aus, oder das Set zeigt auf eigene DNS-Server.

## Aufräumen
Zuerst der VPC das alte Set zuweisen, dann `firma-dhcp` löschen.

## Mehr dazu
[VPC einfach erklärt](einfach-erklaert.md) · [DNS löst nicht auf](../route53/fehlersuche-dns-loest-nicht-auf.md) · [AWS: DHCP Option Sets](https://docs.aws.amazon.com/vpc/latest/userguide/DHCPOptionSet.html)
