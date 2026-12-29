[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# NAT-Instanz statt NAT Gateway

**Dienst:** VPC · **Stichwörter:** vpc, nat, nat instance, nat-instanz, nat gateway ersetzen, source destination check, sourcedestcheck, iptables, masquerade, ip_forward, privates subnetz, internet, kosten sparen, modify-instance-attribute, replace-route

## Ziel
NAT lässt private Instanzen ins Internet, aber niemanden hinein. Hier macht das eine EC2-Instanz statt des teureren NAT Gateways. Fällt sie aus, ist das Internet weg.

Ist nichts anderes verlangt, nimm das [NAT Gateway](nat-gateway-fuer-private-subnetze.md).

## Voraussetzungen
Eine VPC `10.0.0.0/16` mit öffentlichem und privatem Subnetz: [Eigene VPC anlegen](eigene-vpc-mit-subnetzen-anlegen.md).

## Schritte in der Konsole
1. EC2 → **Security Groups** → **Create security group** → `nat-sg`, VPC `firma-vpc`. Inbound: **HTTP** und **HTTPS** von `10.0.0.0/16`. Outbound so lassen.
2. **Launch instance** → `nat-instanz`, Amazon Linux 2023.
3. Network settings → **Edit** → `firma-public-a`, **Auto-assign public IP: Enable**, `nat-sg`.
4. **Advanced details** → **User data**: Skript unten einfügen → **Launch instance**.
5. Instanz → **Actions** → **Networking** → **Change source/destination check** → **Stop** → **Save**.
6. VPC → **Route tables** → `firma-rt-private` → **Edit routes** → `0.0.0.0/0`, Target **Instance** → `nat-instanz` → **Save changes**. Gibt es die Zeile schon, ändere sie.

```bash
#!/bin/bash
dnf install -y iptables-services
systemctl enable --now iptables
echo "net.ipv4.ip_forward=1" > /etc/sysctl.d/custom-ip-forwarding.conf
sysctl -p /etc/sysctl.d/custom-ip-forwarding.conf
KARTE=$(ip route show default | awk '{print $5; exit}')
iptables -t nat -A POSTROUTING -o $KARTE -j MASQUERADE
iptables -F FORWARD
service iptables save
```

## Prüfen
Private Instanz mit [Session Manager](../ssm/session-manager-statt-ssh.md) öffnen:
```bash
curl https://checkip.amazonaws.com
```
Erwartet: die öffentliche IP der NAT-Instanz.

## Typische Fehler
- Kein Internet → Schritt 5 vergessen.
- Route zeigt `blackhole` → NAT-Instanz ist gestoppt oder gelöscht.
- `ping` geht nicht, `curl` schon → in `nat-sg` ICMP aus `10.0.0.0/16` erlauben.
- Skript ohne Wirkung → auf der NAT-Instanz `/var/log/cloud-init-output.log` lesen.

## Aufräumen
Route löschen oder zurück auf das NAT Gateway stellen. Dann Instanz (kostet laufend) und `nat-sg` löschen.

## Mehr dazu
[VPC einfach erklärt](einfach-erklaert.md) · [AWS: NAT-Instanz](https://docs.aws.amazon.com/vpc/latest/userguide/work-with-nat-instances.html)
