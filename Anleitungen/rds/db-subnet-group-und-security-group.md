[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# DB Subnet Group und Security Group für RDS anlegen

**Dienst:** RDS · **Stichwörter:** rds, db subnet group, subnetzgruppe, private subnetze, zwei az, security group, sg-referenz, nur von app-sg, port 5432, port 3306, postgresql, mysql, datenbank netzwerk

## Ziel
Die Datenbank kommt nur in die zwei privaten Subnetze, und nur die App-Security-Group darf auf den DB-Port.

## Voraussetzungen
- VPC `10.0.0.0/16` mit privaten Subnetzen `10.0.11.0/24` und `10.0.12.0/24` in **zwei verschiedenen AZs**, siehe [../vpc/eigene-vpc-mit-subnetzen-anlegen.md](../vpc/eigene-vpc-mit-subnetzen-anlegen.md).
- Security Group der App (EC2), hier `app-sg`. Grundlagen zu SG-Referenzen: [../vpc/security-groups-mit-sg-referenz.md](../vpc/security-groups-mit-sg-referenz.md).

## Schritte in der Konsole
1. VPC → Security groups → Create security group. Name `db-sg`, VPC wählen.
2. Inbound rules → Add rule: Type PostgreSQL (Port 5432) oder MYSQL/Aurora (Port 3306). Source: Custom → `app-sg` auswählen (die SG, nicht eine IP). Outbound so lassen. Create.
3. RDS (nicht DAX, nicht ElastiCache) → Subnet groups → Create DB subnet group.
4. Name `db-subnets`, Description eintragen, VPC wählen.
5. Availability Zones: die zwei AZs der privaten Subnetze. Subnets: **nur** `10.0.11.0/24` und `10.0.12.0/24`. Create.
6. Breadcrumb oben lesen: Steht dort RDS? Wenn DAX oder ElastiCache, warst du im falschen Dienst.

## Schritte mit der CLI
```bash
VPC_ID=vpc-0123456789abcdef0
APP_SG=sg-0aaaaaaaaaaaaaaaa
SUBNET_A=subnet-0aaaaaaaaaaaaaaa1   # 10.0.11.0/24, AZ a
SUBNET_B=subnet-0bbbbbbbbbbbbbbb2   # 10.0.12.0/24, AZ b
PORT=5432                           # MySQL: 3306

# 1. Security Group fuer die DB
DB_SG=$(aws ec2 create-security-group --group-name db-sg \
  --description "DB nur von app-sg" --vpc-id $VPC_ID \
  --query GroupId --output text)

# 2. Eingehend nur der DB-Port, Quelle ist die App-SG (keine CIDR)
aws ec2 authorize-security-group-ingress --group-id $DB_SG \
  --protocol tcp --port $PORT --source-group $APP_SG

# 3. DB Subnet Group nur aus den zwei privaten Subnetzen
aws rds create-db-subnet-group --db-subnet-group-name db-subnets \
  --db-subnet-group-description "Private Subnetze fuer RDS" \
  --subnet-ids $SUBNET_A $SUBNET_B
```
Die Subnet-IDs findest du mit `aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID --query 'Subnets[].[SubnetId,CidrBlock,AvailabilityZone]' --output table`.

## Prüfen, ob es geht
```bash
aws rds describe-db-subnet-groups --db-subnet-group-name db-subnets \
  --query 'DBSubnetGroups[0].Subnets[].[SubnetIdentifier,SubnetAvailabilityZone.Name]' --output table
# erwartet: genau zwei Subnetze, zwei verschiedene AZs

aws ec2 describe-security-groups --group-ids $DB_SG \
  --query 'SecurityGroups[0].IpPermissions' 
# erwartet: Port 5432 (oder 3306), UserIdGroupPairs mit GroupId = app-sg, keine IpRanges
```
Für die Bewertung per Screenshot: In der SG-Ansicht muss die Source-Spalte die SG-ID ganz zeigen.

## Typische Fehler
- Subnet Group im falschen Dienst angelegt (DAX statt RDS) → RDS baut sich beim Anlegen der DB eine eigene Default-Gruppe mit allen Subnetzen → unter RDS → Subnet groups neu anlegen.
- Öffentliche Subnetze mit in der Gruppe → DB könnte in einem öffentlichen Subnetz landen → nur die privaten wählen.
- Fehler, dass die Subnetze nicht genug AZs abdecken → beide Subnetze in derselben AZ → AZ-Spalte prüfen, Subnetz-Namen beweisen keine AZ.
- Inbound mit `0.0.0.0/0` oder dem VPC-CIDR → nicht verlangt und zu offen → Quelle ist die App-SG.
- Name mit Leerzeichen, z. B. `db- subnets` → nach dem Tippen lesen.

## Aufräumen
Erst nach dem Löschen der DB-Instanz (siehe [datenbank-multi-az-mit-secrets-manager.md](datenbank-multi-az-mit-secrets-manager.md)):
1. `aws rds delete-db-subnet-group --db-subnet-group-name db-subnets`
2. `aws ec2 delete-security-group --group-id $DB_SG`

## Passende Policys
- [../../Policy/ec2/ec2-security-groups-in-einer-vpc.md](../../Policy/ec2/ec2-security-groups-in-einer-vpc.md)
