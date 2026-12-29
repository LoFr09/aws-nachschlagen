[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Aurora-Cluster mit Writer und Reader anlegen

**Dienst:** RDS · **Stichwörter:** aurora, aurora cluster, aurora postgresql, aurora mysql, serverless v2, acu, writer, reader, cluster endpoint, reader endpoint, failover, db.serverless, create-db-cluster

## Ziel
Aurora ist die Datenbank von AWS, passend zu PostgreSQL oder MySQL. Eine Instanz schreibt (Writer), eine zweite liest (Reader) und springt bei Ausfall ein.

## Voraussetzungen
[`db-subnets` und `db-sg`](db-subnet-group-und-security-group.md)

## Schritte in der Konsole
1. RDS → **Databases** → **Create database** → **Standard create**.
2. **Engine type**: **Aurora (PostgreSQL Compatible)**.
3. **DB cluster identifier** `shop-aurora`, **Master username** `dbadmin`.
4. **Manage master credentials in AWS Secrets Manager**.
5. **DB instance class**: **Serverless v2**, Kapazität `0.5` bis `2` ACU (Mass für die Leistung).
6. **Availability & durability**: Aurora Replica in einer anderen AZ anlegen.
7. Deine VPC, `db-subnets`, **Public access** **No**, `db-sg` (`default` entfernen).
8. Encryption an lassen → **Create database**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| MySQL | **Aurora (MySQL Compatible)**, Port 3306 |
| feste Grösse | Klasse wie `db.r6g.large` statt Serverless v2 |
| billig, kein Ersatz | Schritt 6: keine Replica |
| Failover testen | Instanz wählen → **Actions** → **Failover** |

## Prüfen
1. `shop-aurora` zeigt eine **Writer instance** und eine **Reader instance**, alle **Available**.
2. **Connectivity & security** zeigt zwei Endpoints: einen zum Schreiben, einen (`cluster-ro`) zum Lesen.

## Typische Fehler
- «read-only» beim Schreiben → App nutzt den Reader Endpoint.
- Kein Failover möglich → nur eine Instanz im Cluster.

## Aufräumen
Falls an: Cluster → **Modify** → **Deletion protection** aus. Dann Cluster wählen → **Actions** → **Delete**, Snapshot abwählen, Namen eintippen. Die Instanzen gehen mit. Beide kosten, solange sie laufen.

## Mehr dazu
[RDS einfach erklärt](einfach-erklaert.md) · [Verbindung testen](verbindung-von-ec2-testen.md) · [AWS: Cluster anlegen](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.CreateInstance.html) · [AWS: Serverless](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.create.html) · [AWS: Löschen](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_DeleteCluster.html)
