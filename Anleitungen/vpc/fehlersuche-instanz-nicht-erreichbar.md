[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler)

# Fehlersuche: Instanz nicht erreichbar (Prüfreihenfolge)

**Dienst:** VPC · **Stichwörter:** fehlersuche, troubleshooting, nicht erreichbar, timeout, connection refused, verbindung verweigert, 403, security group, nacl, route table, internet gateway, öffentliche ip, ssm offline, reachability analyzer

## Ziel

Schnell und in fester Reihenfolge finden, warum eine Instanz (Webserver, SSH, Session Manager) nicht antwortet. Von aussen nach innen, eine Station nach der anderen.

## Voraussetzungen

Instanz-ID ist bekannt. Werte in Variablen:

```bash
export AWS_REGION=eu-central-1
IID=i-0123456789abcdef0
```

## Zuerst das Fehlerbild lesen

| Was du siehst | Bedeutung | Wo suchen |
|---|---|---|
| Timeout, keine Antwort | Paket kommt nicht an: Firewall oder Route | Schritte 2 bis 5 |
| «Connection refused» / Verbindung verweigert | Paket kommt an, aber kein Dienst hört auf dem Port | Schritt 6 |
| HTTP 403 oder 404 | Webserver läuft, Inhalt fehlt (z. B. keine `index.html`) | Schritt 6 |
| HTTP 502/503 vom Load Balancer | ALB läuft, die Targets sind nicht healthy oder antworten fehlerhaft | Target Group, dann diese Liste für die Instanz |
| Session Manager: Instanz fehlt | Agent erreicht AWS nicht oder hat keine Rolle | Schritt 7 |

## Schritte in der Konsole

1. **Instanz läuft?** EC2, Instanz wählen: State **Running**, Status checks beide bestanden.
2. **Öffentliche IP?** Feld **Public IPv4 address** gefüllt? Nur nötig, wenn direkt aus dem Internet zugegriffen wird. Leer → Subnetz vergibt keine öffentliche IP, oder Instanz steht im privaten Subnetz.
3. **Richtige Security Group?** Reiter **Security**: Welche SG hängt dran? Ist es die Projekt-SG und nicht `default` oder `launch-wizard-1`? Inbound-Regel für den Port und die richtige Quelle vorhanden?
4. **Route Table des Subnetzes?** Reiter **Networking**, Subnetz anklicken, Reiter **Route table**: Öffentlich braucht `0.0.0.0/0` → `igw-...`. Privat braucht für Internet `0.0.0.0/0` → `nat-...` (oder Endpoints). Ist das IGW wirklich an diese VPC gehängt?
5. **Network ACL des Subnetzes?** Im Subnetz Reiter **Network ACL**: Port eingehend erlaubt? Antwortports `1024-65535` ausgehend erlaubt? Kein Deny mit kleinerer Nummer davor?
6. **Dienst auf der Instanz?** Über Session Manager oder **Actions**, **Monitor and troubleshoot**, **Get system log**: Läuft der Webserver (`systemctl status httpd`), hört er auf dem Port (`ss -tlnp`), liegt die Startseite da (`/var/www/html/index.html`)? Ist User Data durchgelaufen (`/var/log/cloud-init-output.log`)?
7. **Session Manager?** Hat die Instanz ein Instance Profile mit `AmazonSSMManagedInstanceCore`? Kommt sie zu den SSM-Endpunkten (NAT `available` oder die drei Interface Endpoints, siehe unten)?

Wenn es danach noch unklar ist: VPC-Konsole, **Reachability Analyzer**, Pfad von der Quelle zur Instanz analysieren. Er zeigt die Station, die blockiert.

## Schritte mit der CLI

```bash
# 1. Zustand und Statusprüfungen
aws ec2 describe-instance-status --instance-ids $IID --include-all-instances \
  --query 'InstanceStatuses[].[InstanceState.Name,SystemStatus.Status,InstanceStatus.Status]' --output table

# 2. Öffentliche IP, Subnetz, VPC, Security Groups, Rolle
aws ec2 describe-instances --instance-ids $IID \
  --query 'Reservations[].Instances[].{IP:PublicIpAddress,Privat:PrivateIpAddress,Subnetz:SubnetId,VPC:VpcId,SG:SecurityGroups[].GroupName,Rolle:IamInstanceProfile.Arn}'
SUBNET=$(aws ec2 describe-instances --instance-ids $IID --query 'Reservations[0].Instances[0].SubnetId' --output text)
SG=$(aws ec2 describe-instances --instance-ids $IID --query 'Reservations[0].Instances[0].SecurityGroups[0].GroupId' --output text)

# 3. Eingehende Regeln der Security Group
aws ec2 describe-security-group-rules --filters Name=group-id,Values=$SG \
  --query 'SecurityGroupRules[?IsEgress==`false`].[IpProtocol,FromPort,ToPort,CidrIpv4,ReferencedGroupInfo.GroupId]' --output table

# 4. Route Table des Subnetzes (ohne eigene Verknüpfung gilt die Main Route Table der VPC)
aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=$SUBNET \
  --query 'RouteTables[].Routes[].[DestinationCidrBlock,GatewayId,NatGatewayId,State]' --output table

# 5. Network ACL des Subnetzes
aws ec2 describe-network-acls --filters Name=association.subnet-id,Values=$SUBNET \
  --query 'NetworkAcls[].Entries[].[Egress,RuleNumber,Protocol,PortRange.From,PortRange.To,CidrBlock,RuleAction]' --output table

# 6. Systemlog (zeigt Boot und User Data)
aws ec2 get-console-output --instance-id $IID --latest --output text | tail -40

# 7. Bei Systems Manager angemeldet?
aws ssm describe-instance-information --filters Key=InstanceIds,Values=$IID \
  --query 'InstanceInformationList[].[InstanceId,PingStatus]' --output table
```

Liefert Befehl 4 nichts, hat das Subnetz keine eigene Verknüpfung. Dann die Main Route Table ansehen:

```bash
VPC=$(aws ec2 describe-instances --instance-ids $IID --query 'Reservations[0].Instances[0].VpcId' --output text)
aws ec2 describe-route-tables --filters Name=vpc-id,Values=$VPC Name=association.main,Values=true \
  --query 'RouteTables[].Routes[]' --output table
```

## Prüfen, ob es geht

Nach der Korrektur von aussen: `curl -I http://<öffentliche-ip>` liefert `HTTP/1.1 200 OK`. Für Session Manager: `PingStatus` ist `Online`.

Gegenprobe: Funktioniert eine zweite Instanz im selben Subnetz mit derselben SG, liegt der Fehler auf der Instanz selbst (Dienst, User Data), nicht im Netz.

## Typische Fehler

- Timeout auf Port 80 → Instanz hat die `default`-SG (Launch Template ohne SG) → richtige SG zuweisen.
- Timeout, SG stimmt → keine öffentliche IP. Ein IGW allein genügt nicht.
- Webserver fehlt komplett → User Data konnte `dnf install` nicht ausführen, weil beim Boot kein Internet da war (keine öffentliche IP, NAT noch `pending`) → Netz korrigieren, Instanz ersetzen. User Data läuft nur beim ersten Boot.
- 403 vom Webserver → Apache läuft, aber `/var/www/html/index.html` fehlt → Datei anlegen. Ein Health Check auf `/` sieht die Instanz dann als unhealthy.
- Instanz im privaten Subnetz ohne NAT, Webserver fehlt → `dnf` kommt dort nie ins Internet, Session Manager geht ohne Endpoints auch nicht → Systemlog lesen (`get-console-output`), Webserver ohne Paket bauen: [../ec2/webserver-im-privaten-subnetz-ohne-internet.md](../ec2/webserver-im-privaten-subnetz-ohne-internet.md).
- `aws s3 cp` im User Data scheitert mit `Unable to locate credentials` → Rolle wurde erst nach dem Start der Instanz angehängt → Rolle vor der Instanz bauen.
- `curl` auf die Metadaten gibt 401 → IMDSv2 verlangt zuerst ein Token per `PUT`.
- Subnetz-Name sagt «1a», Instanz steht aber in einer anderen AZ → AZ-Spalte prüfen, nicht den Namen.

## Passende Policys

- [../../Policy/ec2/ec2-ssm-session-manager.md](../../Policy/ec2/ec2-ssm-session-manager.md)
- [../../Policy/ec2/ec2-instance-connect.md](../../Policy/ec2/ec2-instance-connect.md)
- [../../Policy/ec2/ec2-nur-lesen.md](../../Policy/ec2/ec2-nur-lesen.md)
- [../../Policy/vpc/flow-logs-rolle.md](../../Policy/vpc/flow-logs-rolle.md)
