[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# VPC

Wofür: eigenes Netz.

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [VPC planen, wenn nur die Anzahl Hosts gegeben ist](aufgaben/subnetze-nach-anzahl-hosts.md) | cidr berechnen, subnetting, subnetzmaske, anzahl hosts, nutzbare adressen, 5 reservierte, /26, /25, /24, main route table, haupt-routing-tabelle, network acl, http https |
| [Eigene VPC mit öffentlicher und privater Instanz](../ablaeufe/vpc-oeffentliche-und-private-instanz.md) | vpc, subnetz, öffentlich, privat, internet gateway, route table, routing-tabelle, ohne nat, private instanz, sg referenz, python http.server, curl intern, isoliert |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [Eigene VPC mit öffentlichen und privaten Subnetzen über zwei AZ anlegen](eigene-vpc-mit-subnetzen-anlegen.md) | vpc, eigene vpc, subnet, subnetz, public subnet, private subnet, internet gateway, igw, route table, routing, availability zone, az, dns hostnames, map public ip, 0.0.0.0/0 |
| [Fehlersuche: Instanz nicht erreichbar (Prüfreihenfolge)](fehlersuche-instanz-nicht-erreichbar.md) | fehlersuche, troubleshooting, nicht erreichbar, timeout, connection refused, verbindung verweigert, 403, security group, nacl, route table, internet gateway, öffentliche ip, ssm offline, reachability analyzer |
| [VPC Flow Logs in eine CloudWatch Log Group schreiben](flow-logs-aktivieren.md) | flow logs, flow log, vpc flow logs, netzwerk-logs, cloudwatch logs, log group, reject, accept, traffic type, iam rolle, vpc-flow-logs.amazonaws.com, fehlersuche netzwerk |
| [NAT Gateway für private Subnetze einrichten](nat-gateway-fuer-private-subnetze.md) | nat gateway, nat, private subnet, privates subnetz, elastic ip, eip, route table, 0.0.0.0/0, ausgehend internet, outbound, ssm agent, dnf install, available |
| [Network ACL für ein Subnetz anlegen](network-acl-anlegen.md) | network acl, nacl, acl, subnetz firewall, stateless, ephemeral ports, rule number, deny, allow, inbound, outbound, 1024-65535, ip sperren |
| [Security Groups für Web- und Datenbankschicht, mit Verweis auf andere Security Group](security-groups-mit-sg-referenz.md) | security group, sg, firewall, inbound rule, eingehend, source security group, sg referenz, sg-chaining, alb sg, web sg, db sg, port 80, port 443, port 3306, port 5432, least privilege |
| [VPC Endpoints: Gateway Endpoint für S3 und Interface Endpoints für Session Manager](vpc-endpoints-s3-und-ssm.md) | vpc endpoint, gateway endpoint, interface endpoint, privatelink, s3 endpoint, ssm, ssmmessages, ec2messages, session manager, private dns, ohne internet, kein nat, endpoint sg, port 443 |
| [Zwei VPCs mit VPC Peering verbinden](vpc-peering-einrichten.md) | vpc peering, peering connection, pcx, zwei vpcs verbinden, accept, route table, peer vpc, cidr überlappung, nicht transitiv, security group peer, private ip |
