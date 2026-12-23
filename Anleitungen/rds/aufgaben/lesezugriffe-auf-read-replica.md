[Startseite](../../../README.md) · [RDS](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

# Datenbank entlasten mit einer Read Replica

**Dienst:** RDS · **Stichwörter:** read replica, lesereplikat, leselast, nur lesen, replikation, multi-az unterschied, backup retention, replica lag, promote

## Aufgabe

Auswertungen bremsen die produktive Datenbank. Sie sollen auf einer Kopie laufen, die laufend nachgeführt wird und nur Lesen erlaubt.

## Lösung

*Nicht verwechseln:* **Multi-AZ** ist für Ausfälle, der einfache Standby lässt sich nicht lesen. **Read Replica** ist für mehr Leseleistung und hat einen eigenen Endpunkt.

1. **Automatische Backups** der Quelle müssen an sein (Aufbewahrung grösser als 0 Tage).
2. **RDS > Datenbank wählen > Aktionen > Lesereplikat erstellen.** Name, Klasse, kein öffentlicher Zugriff, Security Group der Datenbank.
3. Warten, bis der Status «Verfügbar» ist.
4. Die Auswertung auf den **Endpunkt der Replica** umstellen.

```bash
aws rds modify-db-instance --db-instance-identifier webshop-db \
  --backup-retention-period 1 --apply-immediately
aws rds wait db-instance-available --db-instance-identifier webshop-db
aws rds create-db-instance-read-replica --db-instance-identifier webshop-db-lesen \
  --source-db-instance-identifier webshop-db --db-instance-class db.t4g.micro --no-publicly-accessible
aws rds wait db-instance-available --db-instance-identifier webshop-db-lesen
```

## Prüfen

```bash
aws rds describe-db-instances --db-instance-identifier webshop-db-lesen \
  --query 'DBInstances[0].[DBInstanceStatus,ReadReplicaSourceDBInstanceIdentifier,Endpoint.Address]' --output text
```

Dazu ein `SELECT` auf der Replica: geht. Ein `INSERT`: wird abgelehnt.

## Wenn es nicht geht

- Replica lässt sich nicht erstellen → Backups der Quelle sind aus.
- Neue Daten fehlen → die Replikation hinkt kurz nach, Metrik `ReplicaLag` ansehen.

## Aufräumen

Zuerst die Replica löschen, dann die Quelle. Beides kostet pro Stunde.
