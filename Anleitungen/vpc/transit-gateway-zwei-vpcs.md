[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Zwei VPCs mit einem Transit Gateway verbinden

**Dienst:** VPC · **Stichwörter:** vpc, transit gateway, tgw, attachment, vpc verbinden, hub, route table, propagation, association, tgw-attach, incorrectstate, create-transit-gateway, create-transit-gateway-vpc-attachment

## Ziel
Ein Transit Gateway ist ein Verkehrskreisel für Netze. Jede VPC (eigenes Netz) hängt sich einmal an und erreicht alle anderen.

Nur zwei VPCs? [VPC Peering](vpc-peering-einrichten.md) ist einfacher.

**Kosten:** pro Anschluss und Stunde, dazu der Verkehr.

## Voraussetzungen
`vpc-a` (`10.0.0.0/16`) und `vpc-b` (`10.1.0.0/16`) in derselben Region, je mit Subnetz und Instanz. Die Bereiche dürfen sich nicht überschneiden.

## Schritte in der Konsole
1. VPC → **Transit gateways** → **Create transit gateway** → `firma-tgw`, Häkchen so lassen → erstellen. Warten auf **Available**.
2. **Transit gateway attachments** (Anschlüsse) → **Create transit gateway attachment** → `firma-tgw`, Typ **VPC**, `vpc-a`, pro AZ ein Subnetz → erstellen.
3. Dasselbe für `vpc-b`. Warten, bis beide **Available** sind.
4. **Route tables** → Tabelle von `vpc-a` → **Edit routes** → `10.1.0.0/16`, Target **Transit Gateway** → `firma-tgw` → **Save changes**.
5. Tabelle von `vpc-b` → dasselbe mit `10.0.0.0/16`.
6. Security Group der Instanz in `vpc-b` → **All ICMP - IPv4** von `10.0.0.0/16` → **Save rules**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| dritte VPC dazu | ein Attachment mehr, in **jeder** VPC die Routen zu den anderen |
| Webseite statt Ping | in Schritt 6 **HTTP** |

## Prüfen
Auf der Instanz in `vpc-a`: `ping -c 3` mit der privaten IP aus `vpc-b`. Erwartet: 3 Antworten.

## Typische Fehler
- Ping geht nicht → Route fehlt auf einer Seite.
- Nur manche erreichbar → im Attachment fehlt ein Subnetz ihrer AZ.
- Interne Namen gehen nicht → [Private Zone verknüpfen](../route53/private-hosted-zone-mehrere-vpcs.md).

## Aufräumen
Routen, dann beide Attachments, zuletzt das Transit Gateway löschen.

## Mehr dazu
[VPC einfach erklärt](einfach-erklaert.md) · [AWS-Doku](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-getting-started-console.html)
