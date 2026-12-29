[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# VPC komplett löschen (richtige Reihenfolge)

**Dienst:** VPC · **Stichwörter:** vpc, löschen, aufräumen, delete-vpc, dependencyviolation, has dependencies and cannot be deleted, netzwerkkarte, eni, subnet, route table, internet gateway, skript, cleanup

## Ziel
Eine Übungs-VPC (eigenes Netz) mit allem darin löschen. In der Konsole geht es am einfachsten.

**Achtung:** Das lässt sich nicht rückgängig machen. Nie die Default-VPC nehmen.

## Voraussetzungen
Diese Dinge zuerst löschen, falls vorhanden:
- Auto Scaling Groups, sonst starten sie neue Instanzen
- Load Balancer und Target Groups
- RDS, ECS-Services, EKS-Cluster, EFS-Mount-Targets, Lambda-Funktionen in der VPC
- [Transit Gateway Attachments](transit-gateway-zwei-vpcs.md) und [Peerings](vpc-peering-einrichten.md)

## Schritte in der Konsole
1. VPC → **Your VPCs** → **VPC ID** notieren. Lösche nur, was diese ID zeigt.
2. EC2 → **Instances** → markieren → **Instance state** → **Terminate instance**.
3. VPC → **NAT gateways** → **Actions** → **Delete NAT gateway**. Warten, bis **Deleted** steht.
4. **Endpoints** → markieren → **Actions** → **Delete VPC endpoints**.
5. **Elastic IPs** → nur Adressen der Übung → **Actions** → **Release Elastic IP addresses**.
6. **Your VPCs** → VPC → **Actions** → **Delete VPC** → `delete` eintippen → **Delete**.

Subnetze, Route Tables, Security Groups, Network ACLs und Internet Gateway gehen automatisch mit.

## Prüfen
1. Die VPC steht nicht mehr unter **Your VPCs**.
2. **Elastic IPs** ist leer. Ungenutzte Adressen kosten weiter.

## Typische Fehler
- AWS zeigt noch Ressourcen an → diese löschen und Schritt 6 wiederholen.
- Unklar, was noch da ist → EC2 → **Network Interfaces**, nach der VPC ID suchen. **Description** nennt meist den Dienst.
- `DependencyViolation` bei einer Security Group → eine andere Gruppe verweist darauf. Diese Regel zuerst löschen.
- Instanzen kommen wieder → Auto Scaling Group löschen.

## Aufräumen
Nichts mehr.

## Mehr dazu
[VPC einfach erklärt](einfach-erklaert.md) · [Eigene VPC anlegen](eigene-vpc-mit-subnetzen-anlegen.md) · [AWS: VPC löschen](https://docs.aws.amazon.com/vpc/latest/userguide/delete-vpc.html)
