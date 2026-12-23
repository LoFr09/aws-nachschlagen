[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Datenbank-Logs nach CloudWatch schicken

**Dienst:** RDS · **Stichwörter:** rds, logs, cloudwatch logs, log exports, postgresql log, slow query log, slowquery, langsame abfragen, error log, enable-log-types, log_min_duration_statement, cloudwatch-logs-export-configuration

## Ziel
Die Logs von `webshop-db` stehen in CloudWatch Logs, inklusive Abfragen, die länger als 1 Sekunde dauern.

## Voraussetzungen
- DB `webshop-db` mit eigener Parameter Group `webshop-params`: [parameter-group-anpassen.md](parameter-group-anpassen.md).
- CloudWatch Logs kostet nach Datenmenge.

## Schritte in der Konsole
1. RDS → **Parameter groups** → `webshop-params` → **Edit**.
2. PostgreSQL: `log_min_duration_statement` = `1000`. MySQL: `slow_query_log` = `1`, `long_query_time` = `1`, `log_output` = `FILE`.
3. **Save changes**.
4. **Databases** → `webshop-db` → **Modify**.
5. **Log exports**: PostgreSQL log, oder bei MySQL Error log und Slow query log → **Continue** → **Modify DB instance**.
6. CloudWatch → **Log groups** → `/aws/rds/instance/webshop-db/…` → Aufbewahrung setzen, z. B. 7 Tage.

## Schritte mit der CLI
PostgreSQL:
```bash
DB_ID=webshop-db
PG=webshop-params

# 1. Langsame Abfragen protokollieren (Wert in Millisekunden)
aws rds modify-db-parameter-group --db-parameter-group-name $PG \
  --parameters "ParameterName=log_min_duration_statement,ParameterValue=1000,ApplyMethod=immediate"

# 2. Export einschalten (wirkt sofort)
aws rds modify-db-instance --db-instance-identifier $DB_ID \
  --cloudwatch-logs-export-configuration '{"EnableLogTypes":["postgresql"]}'
aws rds wait db-instance-available --db-instance-identifier $DB_ID

# 3. Aufbewahrung setzen, sonst bleiben die Logs für immer
aws logs put-retention-policy --log-group-name /aws/rds/instance/$DB_ID/postgresql \
  --retention-in-days 7
```
MySQL statt Schritt 1 und 2 (Log Groups heissen dann `/error` und `/slowquery`):
```bash
aws rds modify-db-parameter-group --db-parameter-group-name $PG --parameters \
  "ParameterName=slow_query_log,ParameterValue=1,ApplyMethod=immediate" \
  "ParameterName=long_query_time,ParameterValue=1,ApplyMethod=immediate" \
  "ParameterName=log_output,ParameterValue=FILE,ApplyMethod=immediate"
aws rds modify-db-instance --db-instance-identifier $DB_ID \
  --cloudwatch-logs-export-configuration '{"EnableLogTypes":["error","slowquery"]}'
```

## Prüfen, ob es geht
```bash
aws rds describe-db-instances --db-instance-identifier $DB_ID \
  --query 'DBInstances[0].EnabledCloudwatchLogsExports'
# erwartet: ["postgresql"]
```
In der DB `SELECT pg_sleep(2);` ausführen (MySQL: `SELECT SLEEP(2);`), dann nach etwa einer Minute:
```bash
aws logs filter-log-events --log-group-name /aws/rds/instance/$DB_ID/postgresql \
  --filter-pattern pg_sleep --query 'events[].message'
# erwartet: Zeile mit "duration: 2..." und der Abfrage
```

## Typische Fehler
- `ResourceNotFoundException` bei Schritt 3 → Log Group entsteht erst mit dem ersten Log, kurz warten.
- Log Group da, langsame Abfragen fehlen → Parameter Group hängt nicht an der DB oder wartet auf den Neustart.
- MySQL: `slowquery` bleibt leer → `log_output` steht auf `TABLE` statt `FILE`.

## Aufräumen
Bei MySQL `error` und `slowquery` statt `postgresql`, dazu die drei MySQL-Parameter.
```bash
aws rds modify-db-instance --db-instance-identifier $DB_ID \
  --cloudwatch-logs-export-configuration '{"DisableLogTypes":["postgresql"]}'
aws logs delete-log-group --log-group-name /aws/rds/instance/$DB_ID/postgresql
aws rds reset-db-parameter-group --db-parameter-group-name $PG \
  --parameters "ParameterName=log_min_duration_statement,ApplyMethod=immediate"
```

## Mehr dazu
- [AWS: RDS-Logs nach CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_LogAccess.Procedural.UploadtoCloudWatch.html)
- [AWS: MySQL-Logs](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_LogAccess.MySQLDB.PublishtoCloudWatchLogs.html)
- [AWS: PostgreSQL-Abfragen protokollieren](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_LogAccess.Concepts.PostgreSQL.Query_Logging.html)
- [Logs Insights](../cloudwatch/logs-insights-abfrage.md)
