[Startseite](../../README.md) · [VPC](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Security Groups für Web- und Datenbankschicht, mit Verweis auf andere Security Group

**Dienst:** VPC · **Stichwörter:** security group, sg, firewall, inbound rule, eingehend, source security group, sg referenz, sg-chaining, alb sg, web sg, db sg, port 80, port 443, port 3306, port 5432, least privilege

## Ziel

Drei Security Groups, die aufeinander verweisen: Der Load Balancer nimmt HTTP aus dem Internet an, die Webserver nehmen nur Verkehr vom Load Balancer an, die Datenbank nur Verkehr von den Webservern. Keine IP-Bereiche zwischen den Schichten, sondern Verweise auf die Security Group.

## Voraussetzungen

Eigene VPC: [eigene-vpc-mit-subnetzen-anlegen.md](eigene-vpc-mit-subnetzen-anlegen.md).

Merke: Security Groups sind stateful. Eine erlaubte Anfrage darf automatisch antworten, eine Regel für den Rückweg braucht es nicht. Es gibt nur Allow-Regeln, keine Deny-Regeln. Eine neue Security Group erlaubt ausgehend alles und eingehend nichts.

## Schritte in der Konsole

1. VPC- oder EC2-Konsole, **Security Groups**, **Create security group**.
2. ALB-Gruppe: Name `firma-alb-sg`, Description ausfüllen (Pflicht), VPC: die eigene VPC (nicht die Default-VPC). Inbound rule: Type **HTTP**, Source `0.0.0.0/0`. Bei HTTPS zusätzlich Type **HTTPS**, Source `0.0.0.0/0`. **Create security group**.
3. Web-Gruppe: Name `firma-web-sg`, gleiche VPC. Inbound rule: Type **HTTP**, Source **Custom**, im Feld daneben `firma-alb-sg` eintippen und die vorgeschlagene `sg-...` wählen.
4. DB-Gruppe: Name `firma-db-sg`, gleiche VPC. Inbound rule: Type **MySQL/Aurora** (3306) oder **PostgreSQL** (5432), Source **Custom**, `firma-web-sg` wählen.
5. Die Gruppen beim Anlegen der Ressourcen wirklich zuweisen: ALB bekommt `firma-alb-sg`, Launch Template oder Instanz bekommt `firma-web-sg`, RDS bekommt `firma-db-sg`.

## Schritte mit der CLI

```bash
export AWS_REGION=eu-central-1
# VPC_ID aus der VPC-Anleitung

# 1. Gruppen anlegen (description ist Pflicht)
ALB_SG=$(aws ec2 create-security-group --group-name firma-alb-sg --description "ALB aus dem Internet" \
  --vpc-id $VPC_ID --query GroupId --output text)
WEB_SG=$(aws ec2 create-security-group --group-name firma-web-sg --description "Webserver nur vom ALB" \
  --vpc-id $VPC_ID --query GroupId --output text)
DB_SG=$(aws ec2 create-security-group --group-name firma-db-sg --description "DB nur von den Webservern" \
  --vpc-id $VPC_ID --query GroupId --output text)

# 2. ALB: HTTP aus dem Internet
aws ec2 authorize-security-group-ingress --group-id $ALB_SG --protocol tcp --port 80 --cidr 0.0.0.0/0

# 3. Web: HTTP nur von der ALB-Gruppe (Verweis statt CIDR)
aws ec2 authorize-security-group-ingress --group-id $WEB_SG --protocol tcp --port 80 --source-group $ALB_SG

# 4. DB: MySQL nur von der Web-Gruppe (für PostgreSQL --port 5432)
aws ec2 authorize-security-group-ingress --group-id $DB_SG --protocol tcp --port 3306 --source-group $WEB_SG

# Variante mit Beschreibung der Regel (lange Form). Beschreibung ohne Leerzeichen, dann gibt es kein Quoting-Problem
aws ec2 authorize-security-group-ingress --group-id $WEB_SG \
  --ip-permissions 'IpProtocol=tcp,FromPort=443,ToPort=443,UserIdGroupPairs=[{GroupId='$ALB_SG',Description=HTTPS-vom-ALB}]'
```

SSH (Port 22) nur, wenn die Aufgabe es verlangt, und dann nur von einem bestimmten Bereich, z. B. `--cidr 203.0.113.0/24`. Für den Zugriff auf Instanzen ist Session Manager besser, der braucht keine eingehende Regel.

## Prüfen, ob es geht

```bash
aws ec2 describe-security-group-rules --filters Name=group-id,Values=$WEB_SG \
  --query 'SecurityGroupRules[?IsEgress==`false`].[FromPort,ToPort,CidrIpv4,ReferencedGroupInfo.GroupId]' --output table
```
Erwartet: Port 80, keine CIDR, in der letzten Spalte die ID von `firma-alb-sg`.

Welche Gruppe hängt an welcher Ressource:
```bash
aws ec2 describe-network-interfaces --filters Name=group-id,Values=$WEB_SG \
  --query 'NetworkInterfaces[].[NetworkInterfaceId,Description,PrivateIpAddress]' --output table
```
Leer heisst: keine Ressource benutzt diese Gruppe.

In der Konsole: Security Group wählen, Reiter **Inbound rules**, Spalte **Source** zeigt `sg-...`.

## Typische Fehler

- Webserver antwortet nicht, Timeout → Instanz hat die `default`-SG oder `launch-wizard-1` statt der Projekt-SG (z. B. Launch Template ohne Security Group) → Security Group an der Instanz bzw. im Launch Template prüfen und tauschen.
- Source-Gruppe lässt sich nicht auswählen → die Gruppen liegen in verschiedenen VPCs → alle in derselben VPC anlegen.
- Datenbank nicht erreichbar, obwohl Regel stimmt → die Regel verweist auf die Web-SG, aber die Instanz hat eine andere SG → die SG an der Instanz muss genau die referenzierte sein.
- Health Checks des Load Balancers schlagen fehl → Web-SG erlaubt den Health-Check-Port nicht vom ALB → gleiche Regel für den Health-Check-Port.
- Gruppe lässt sich nicht löschen → sie wird von einer anderen Gruppe referenziert oder hängt an einer ENI → zuerst die verweisende Regel bzw. die Ressource entfernen.
- Instanz A erreicht Instanz B im selben VPC nicht, `curl` hängt → Regel bei B hat als Quelle die eigene Heim-IP (`x.x.x.x/32`) statt der SG von A. Verkehr innerhalb der VPC kommt von der privaten IP von A, nicht von zu Hause → Quelle auf die SG von A setzen.

## Aufräumen

1. Ressourcen löschen, die die Gruppen benutzen (Instanzen, ALB, RDS).
2. Regeln mit Verweis entfernen oder Gruppen von unten nach oben löschen: zuerst `firma-db-sg`, dann `firma-web-sg`, dann `firma-alb-sg`.

Verweist eine Gruppe auf eine andere, die du zuerst löschen willst, meldet AWS `DependencyViolation`. Dann zuerst die Regel mit dem Verweis entfernen:

```bash
# Regel «Port 80 von WEB_SG» aus der DB-Gruppe entfernen (Port und Gruppen anpassen)
aws ec2 revoke-security-group-ingress --group-id $DB_SG \
  --ip-permissions 'IpProtocol=tcp,FromPort=80,ToPort=80,UserIdGroupPairs=[{GroupId='$WEB_SG'}]'
```

```bash
aws ec2 delete-security-group --group-id $DB_SG
aws ec2 delete-security-group --group-id $WEB_SG
aws ec2 delete-security-group --group-id $ALB_SG
```

## Passende Policys

- [../../Policy/ec2/ec2-security-groups-in-einer-vpc.md](../../Policy/ec2/ec2-security-groups-in-einer-vpc.md)
- [../../Policy/ec2/ec2-ssm-session-manager.md](../../Policy/ec2/ec2-ssm-session-manager.md)
