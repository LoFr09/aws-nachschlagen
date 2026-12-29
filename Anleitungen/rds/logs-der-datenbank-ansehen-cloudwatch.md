[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Logs der Datenbank ansehen (CloudWatch)

## Ziel
Die Logs (Protokolle) der Datenbank stehen in CloudWatch. Auch Abfragen, die länger als 1 Sekunde dauern.

## Voraussetzungen
[Eigene Parameter Group](einstellungen-der-datenbank-aendern-parameter-group.md) `webshop-params` an der Datenbank.

## Schritte in der Konsole
1. RDS → **Parameter groups** → `webshop-params` → **Edit**.
2. `log_min_duration_statement` = `1000` (Millisekunden) → **Save changes**.
3. **Databases** → `webshop-db` → **Modify**.
4. **Log exports**: **PostgreSQL log** ankreuzen → **Continue** → **Modify DB instance**.
5. CloudWatch → **Log groups** → `/aws/rds/instance/webshop-db/postgresql` → Aufbewahrung `7` Tage. Sonst bleiben die Logs für immer.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| MySQL, langsame Abfragen | `slow_query_log` = `1`, `long_query_time` = `1`, `log_output` = `FILE`, Export **Slow query log** |
| MySQL, Fehler | Export **Error log** |
| ab 5 Sekunden | `5000`, bei MySQL `5` |
| Alarm bei Fehlern | [Metric Filter](../cloudwatch/ein-wort-in-den-logs-zaehlen-metric-filter.md) auf die Log Group |

## Prüfen
1. [An der Datenbank anmelden](vom-server-auf-die-datenbank-verbinden.md) und `SELECT pg_sleep(2);` ausführen. MySQL: `SELECT SLEEP(2);`
2. Nach etwa einer Minute in der Log Group nach `pg_sleep` suchen. Es kommt eine Zeile mit `duration: 2…`.

## Typische Fehler
- Log Group fehlt → sie entsteht erst mit dem ersten Log, kurz warten.
- Langsame Abfragen fehlen → Parameter Group nicht angehängt, oder Neustart fehlt.
- MySQL: `slowquery` ist leer → `log_output` muss `FILE` sein.

## Aufräumen
Bei der Datenbank **Log exports** abwählen, Parameter zurücksetzen (**Edit** → **Reset**), dann die Log Group löschen. CloudWatch kostet nach Datenmenge.

## Mehr dazu
[RDS einfach erklärt](einfach-erklaert.md) · [Logs durchsuchen](../cloudwatch/in-logs-suchen-logs-insights.md) · [AWS: Logs nach CloudWatch](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_LogAccess.Procedural.UploadtoCloudWatch.html) · [AWS: MySQL](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_LogAccess.MySQLDB.PublishtoCloudWatchLogs.html) · [AWS: PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_LogAccess.Concepts.PostgreSQL.Query_Logging.html)

---

**Dienst:** RDS · **Stichwörter:** rds, logs, cloudwatch logs, log exports, postgresql log, slow query log, slowquery, langsame abfragen, error log, enable-log-types, log_min_duration_statement, cloudwatch-logs-export-configuration, Datenbank-Logs
