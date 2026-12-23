[Startseite](../../../README.md) · [RDS](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Datenbank entlasten mit einer Read Replica

**Dienst:** RDS · **Stichwörter:** read replica, lesereplikat, leselast, nur lesen, replikation, multi-az unterschied, backup retention, replica lag, promote

## Aufgabe

Auswertungen bremsen die produktive Datenbank. Sie sollen auf einer Kopie laufen, die laufend nachgeführt wird und nur Lesen erlaubt.

## Lösung

*Nicht verwechseln:* **Multi-AZ** ist für Ausfälle, der einfache Standby lässt sich nicht lesen. **Read Replica** ist für mehr Leseleistung und hat einen eigenen Endpunkt.

1. **Automatische Backups** der Quelle müssen an sein (Aufbewahrung grösser als 0 Tage).
2. Verwaltet RDS das **Masterpasswort in Secrets Manager**, geht keine Replica (ausser bei SQL Server und Db2). Zuerst ausschalten: **Ändern**, Verwaltung in Secrets Manager abwählen, eigenes neues Passwort setzen, sofort anwenden. RDS löscht dabei sein Secret. Der erste Codeblock legt dafür ein eigenes an.
3. **RDS > Datenbank wählen > Aktionen > Lesereplikat erstellen.** Name, Klasse, kein öffentlicher Zugriff, Security Group der Datenbank.
4. Warten, bis der Status «Verfügbar» ist.
5. Die Auswertung auf den **Endpunkt der Replica** umstellen.

```bash
# Nur wenn RDS das Masterpasswort verwaltet: eigenes Secret anlegen, dann Verwaltung beenden
DB_USER=$(aws rds describe-db-instances --db-instance-identifier webshop-db \
  --query 'DBInstances[0].MasterUsername' --output text)
PW=$(aws secretsmanager get-random-password --password-length 30 --exclude-punctuation \
  --query RandomPassword --output text)
aws secretsmanager create-secret --name webshop-db-master \
  --secret-string "{\"username\":\"$DB_USER\",\"password\":\"$PW\"}" &&
aws rds modify-db-instance --db-instance-identifier webshop-db \
  --no-manage-master-user-password --master-user-password "$PW" --apply-immediately \
  --query DBInstance.DBInstanceStatus
unset PW

# Warten, bis hier "None" steht
until [ "$(aws rds describe-db-instances --db-instance-identifier webshop-db \
  --query 'DBInstances[0].MasterUserSecret.SecretArn' --output text)" = None ]; do sleep 15; done
aws rds wait db-instance-available --db-instance-identifier webshop-db
```

Anwendungen lesen das Passwort danach aus dem Secret `webshop-db-master`.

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

- Replica lässt sich nicht erstellen → Backups der Quelle sind aus, oder RDS verwaltet das Masterpasswort noch in Secrets Manager.
- Neue Daten fehlen → die Replikation hinkt kurz nach, Metrik `ReplicaLag` ansehen.

## Aufräumen

Zuerst die Replica löschen, dann die Quelle. Beides kostet pro Stunde.

```bash
aws rds delete-db-instance --db-instance-identifier webshop-db-lesen --skip-final-snapshot
aws rds wait db-instance-deleted --db-instance-identifier webshop-db-lesen

# Bleibt die Quelle: Passwort wieder von RDS verwalten lassen (neues Secret)
aws rds modify-db-instance --db-instance-identifier webshop-db \
  --manage-master-user-password --apply-immediately

# Eigenes Secret löschen, erst wenn es niemand mehr braucht
aws secretsmanager delete-secret --secret-id webshop-db-master --recovery-window-in-days 7
```

## Mehr dazu

- [AWS: Masterpasswort in Secrets Manager, Einschränkungen](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-secrets-manager.html)
- [AWS: Read Replica erstellen](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.Create.html)
