[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# VPC

Wofür: eigenes Netz.

**Neu hier oder unbekannte Aufgabe? Zuerst: [VPC einfach erklärt](einfach-erklaert.md)**

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [VPC planen, wenn nur die Anzahl Hosts gegeben ist](aufgaben/subnetze-nach-anzahl-hosts.md) | cidr berechnen, subnetting, subnetzmaske, anzahl hosts, nutzbare adressen, 5 reservierte, /26, /25, /24, main route table, haupt-routing-tabelle, network acl, http https |
| [Eigene VPC mit öffentlicher und privater Instanz](../ablaeufe/vpc-oeffentliche-und-private-instanz.md) | vpc, subnetz, öffentlich, privat, internet gateway, route table, routing-tabelle, ohne nat, private instanz, sg referenz, python http.server, curl intern, isoliert |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [VPC einfach erklärt](einfach-erklaert.md) | vpc, netzwerk, einfach erklärt, überblick, subnetz, firewall, was nehme ich, vpn, unbekannte aufgabe |
| [Bastion Host einrichten (SSH-Sprung in private Subnetze)](bastion-host-einrichten.md) | vpc, bastion, bastion host, jump host, sprungserver, ssh, proxyjump, privates subnetz, private instanz, key pair, security group, port 22, permission denied publickey, connection timed out |
| [DNS-Einstellungen der VPC und DHCP Option Set](dns-einstellungen-und-dhcp-options.md) | vpc, dns, enablednssupport, enablednshostnames, dns hostnames, dns resolution, dhcp, dhcp option set, domain-name, domain-name-servers, amazonprovideddns, resolv.conf, suchdomain, ntp, associate-dhcp-options |
| [Eigene VPC mit öffentlichen und privaten Subnetzen über zwei AZ anlegen](eigene-vpc-mit-subnetzen-anlegen.md) | vpc, eigene vpc, subnet, subnetz, public subnet, private subnet, internet gateway, igw, route table, routing, availability zone, az, dns hostnames, map public ip, 0.0.0.0/0 |
| [Fehlersuche: Instanz nicht erreichbar (Prüfreihenfolge)](fehlersuche-instanz-nicht-erreichbar.md) | fehlersuche, troubleshooting, nicht erreichbar, timeout, connection refused, verbindung verweigert, 403, security group, nacl, route table, internet gateway, öffentliche ip, ssm offline, reachability analyzer |
| [VPC Flow Logs in eine CloudWatch Log Group schreiben](flow-logs-aktivieren.md) | flow logs, flow log, vpc flow logs, netzwerk-logs, cloudwatch logs, log group, reject, accept, traffic type, iam rolle, vpc-flow-logs.amazonaws.com, fehlersuche netzwerk |
| [IPv6 in der VPC einschalten, privat mit Egress-only Internet Gateway](ipv6-aktivieren-mit-egress-only-gateway.md) | vpc, ipv6, dual stack, egress-only internet gateway, eigw, ::/0, /56, /64, ipv6 cidr, privates subnetz ipv6, create-egress-only-internet-gateway, associate-vpc-cidr-block, there are existing ipv6 routes |
| [Managed Prefix List in Security Group und Route Table verwenden](managed-prefix-list-verwenden.md) | vpc, prefix list, managed prefix list, pl-, ip-liste, security group, cloudfront origin-facing, com.amazonaws.global.cloudfront.origin-facing, max entries, rulespersecuritygrouplimitexceeded, create-managed-prefix-list |
| [NAT-Instanz statt NAT Gateway](nat-gateway-ersetzen-mit-nat-instanz.md) | vpc, nat, nat instance, nat-instanz, nat gateway ersetzen, source destination check, sourcedestcheck, iptables, masquerade, ip_forward, privates subnetz, internet, kosten sparen, modify-instance-attribute, replace-route |
| [NAT Gateway für private Subnetze einrichten](nat-gateway-fuer-private-subnetze.md) | nat gateway, nat, private subnet, privates subnetz, elastic ip, eip, route table, 0.0.0.0/0, ausgehend internet, outbound, ssm agent, dnf install, available |
| [Network ACL für ein Subnetz anlegen](network-acl-anlegen.md) | network acl, nacl, acl, subnetz firewall, stateless, ephemeral ports, rule number, deny, allow, inbound, outbound, 1024-65535, ip sperren |
| [Reachability Analyzer: finden, was die Verbindung blockiert](reachability-analyzer-verwenden.md) | vpc, reachability analyzer, network insights, erreichbarkeit, verbindung prüfen, security group blockiert, route fehlt, nacl, eni_sg_rules_mismatch, no_route_to_destination, subnet_acl_restriction, start-network-insights-analysis |
| [Security Groups für Web- und Datenbankschicht, mit Verweis auf andere Security Group](security-groups-mit-sg-referenz.md) | security group, sg, firewall, inbound rule, eingehend, source security group, sg referenz, sg-chaining, alb sg, web sg, db sg, port 80, port 443, port 3306, port 5432, least privilege |
| [Zwei VPCs mit einem Transit Gateway verbinden](transit-gateway-zwei-vpcs.md) | vpc, transit gateway, tgw, attachment, vpc verbinden, hub, route table, propagation, association, tgw-attach, incorrectstate, create-transit-gateway, create-transit-gateway-vpc-attachment |
| [VPC Endpoints: Gateway Endpoint für S3 und Interface Endpoints für Session Manager](vpc-endpoints-s3-und-ssm.md) | vpc endpoint, gateway endpoint, interface endpoint, privatelink, s3 endpoint, ssm, ssmmessages, ec2messages, session manager, private dns, ohne internet, kein nat, endpoint sg, port 443 |
| [VPC komplett löschen (richtige Reihenfolge)](vpc-mit-cli-komplett-loeschen.md) | vpc, löschen, aufräumen, delete-vpc, dependencyviolation, has dependencies and cannot be deleted, netzwerkkarte, eni, subnet, route table, internet gateway, skript, cleanup |
| [Zwei VPCs mit VPC Peering verbinden](vpc-peering-einrichten.md) | vpc peering, peering connection, pcx, zwei vpcs verbinden, accept, route table, peer vpc, cidr überlappung, nicht transitiv, security group peer, private ip |
