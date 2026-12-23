[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Aurora-Cluster mit Writer und Reader anlegen

**Dienst:** RDS · **Stichwörter:** aurora, aurora cluster, aurora postgresql, aurora mysql, serverless v2, acu, writer, reader, cluster endpoint, reader endpoint, failover, db.serverless, create-db-cluster

## Ziel
Aurora-PostgreSQL-Cluster `shop-aurora` mit einem Writer und einem Reader, Serverless v2, privat, verschlüsselt.

## Voraussetzungen
`db-subnets` und `db-sg` vorhanden: [db-subnet-group-und-security-group.md](db-subnet-group-und-security-group.md). Beide Instanzen kosten, solange sie laufen.

## Schritte in der Konsole
1. RDS → **Databases** → **Create database**.
2. **Engine type**: **Aurora (PostgreSQL Compatible)**.
3. **DB cluster identifier** `shop-aurora`, Master username `dbadmin`.
4. **Manage master credentials in AWS Secrets Manager** wählen.
5. **DB instance class**: **Serverless v2**, Kapazität `0.5` bis `2` ACU.
6. **Availability & durability**: Aurora Replica in einer anderen AZ anlegen.
7. VPC, `db-subnets`, Public access **No**, `db-sg` (die `default`-SG entfernen).
8. Encryption eingeschaltet lassen → **Create database**.

## Schritte mit der CLI
```bash
CLUSTER=shop-aurora
DB_SG=$(aws ec2 describe-security-groups --filters Name=group-name,Values=db-sg \
  --query 'SecurityGroups[0].GroupId' --output text)

# 1. Cluster (nur Speicher und Endpoints)
aws rds create-db-cluster --db-cluster-identifier $CLUSTER \
  --engine aurora-postgresql \
  --master-username dbadmin --manage-master-user-password \
  --database-name shop \
  --db-subnet-group-name db-subnets --vpc-security-group-ids $DB_SG \
  --serverless-v2-scaling-configuration MinCapacity=0.5,MaxCapacity=2 \
  --storage-encrypted --backup-retention-period 1
aws rds wait db-cluster-available --db-cluster-identifier $CLUSTER

# 2. Writer (die erste Instanz) und Reader
for NAME in shop-aurora-1 shop-aurora-2; do
  aws rds create-db-instance --db-instance-identifier $NAME \
    --db-cluster-identifier $CLUSTER \
    --engine aurora-postgresql --db-instance-class db.serverless
  aws rds wait db-instance-available --db-instance-identifier $NAME
done
```
MySQL: `--engine aurora-mysql`, Port 3306. Feste Grösse statt Serverless: Klasse wie `db.r6g.large` und die Zeile `--serverless-v2-scaling-configuration` weglassen.

## Prüfen, ob es geht
```bash
aws rds describe-db-clusters --db-cluster-identifier $CLUSTER \
  --query 'DBClusters[0].{Status:Status,Schreiben:Endpoint,Lesen:ReaderEndpoint,Verschluesselt:StorageEncrypted,Mitglieder:DBClusterMembers[].[DBInstanceIdentifier,IsClusterWriter]}'
# erwartet: available, zwei Endpoints, Verschluesselt true, ein Mitglied true und eines false
```
Failover testen, danach zeigt derselbe Befehl den anderen Writer:
```bash
aws rds failover-db-cluster --db-cluster-identifier $CLUSTER
```

## Typische Fehler
- Verbindung geht nicht, Cluster ist da → mit der CLI entsteht keine Instanz automatisch, Schritt 2.
- `db.serverless` abgelehnt → Kapazität am Cluster fehlt oder Version unterstützt es nicht.
- Schreiben scheitert mit «read-only» → App nutzt den Reader Endpoint, zum Schreiben den Cluster Endpoint nehmen.
- Kein Failover möglich → nur eine Instanz im Cluster.

## Aufräumen
```bash
aws rds modify-db-cluster --db-cluster-identifier $CLUSTER --no-deletion-protection --apply-immediately
aws rds delete-db-instance --db-instance-identifier shop-aurora-2
aws rds delete-db-instance --db-instance-identifier shop-aurora-1
aws rds wait db-instance-deleted --db-instance-identifier shop-aurora-2
aws rds wait db-instance-deleted --db-instance-identifier shop-aurora-1
aws rds delete-db-cluster --db-cluster-identifier $CLUSTER \
  --skip-final-snapshot --delete-automated-backups
aws rds wait db-cluster-deleted --db-cluster-identifier $CLUSTER
```

## Mehr dazu
- [AWS: Aurora-Cluster anlegen](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.CreateInstance.html)
- [AWS: Aurora Serverless anlegen](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.create.html)
- [AWS: Aurora löschen](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_DeleteCluster.html)
- [Verbindung testen](verbindung-von-ec2-testen.md)
