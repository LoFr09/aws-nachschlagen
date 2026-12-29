[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# NAT Gateway für private Subnetze einrichten

**Dienst:** VPC · **Stichwörter:** nat gateway, nat, private subnet, privates subnetz, elastic ip, eip, route table, 0.0.0.0/0, ausgehend internet, outbound, ssm agent, dnf install, available

## Ziel
Ein NAT Gateway ist eine Tür, die nur nach aussen aufgeht. Private Instanzen laden damit Updates, aber niemand kommt von aussen hinein.

## Voraussetzungen
Eine [VPC mit Subnetzen](eigene-vpc-mit-subnetzen-anlegen.md). **Kosten:** pro Stunde, auch ohne Nutzung.

## Schritte in der Konsole
1. VPC → **NAT gateways** → **Create NAT gateway** → Name `firma-nat-a`.
2. Fragt AWS nach **Availability mode**: nicht **Regional** wählen.
3. Subnet: das **öffentliche** Subnetz `10.0.1.0/24`. Connectivity type **Public**.
4. **Allocate Elastic IP** (feste öffentliche IP) → **Create NAT gateway**.
5. Warten, bis **Available** steht. Erst dann private Instanzen starten.
6. **Route tables** → private Route Table (Wegweiser) → **Routes** → **Edit routes** → **Add route**.
7. `0.0.0.0/0`, Target **NAT Gateway** → `firma-nat-a` → **Save changes**.
8. **Subnet associations**: beide privaten Subnetze stehen dort.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| ein NAT Gateway pro AZ | in jeder AZ ein NAT und eine eigene private Route Table |
| ein NAT Gateway für alle AZ | **Availability mode** **Regional**, VPC statt Subnetz wählen |
| kein NAT erlaubt | [VPC Endpoints](vpc-endpoints-s3-und-ssm.md) |

## Prüfen
Private Instanz mit [Session Manager](../ssm/session-manager-statt-ssh.md) öffnen: `curl -sI https://aws.amazon.com` gibt eine Antwort.

## Typische Fehler
- Kein Internet → NAT steht im privaten Subnetz, oder Route in falscher Tabelle.
- Instanz startete vor dem NAT → neu starten, sonst ersetzen. User Data läuft nur beim ersten Start.
- NAT **Failed** → Meldung lesen, z. B. Elastic IP schon vergeben.

## Aufräumen
Route, dann NAT löschen. Nach **Deleted** die Elastic IP freigeben, sonst kostet sie.

## Mehr dazu
[VPC einfach erklärt](einfach-erklaert.md) · [AWS-Doku](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-working-with.html)
