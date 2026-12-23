[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Dump in die Datenbank importieren (PostgreSQL und MySQL)

**Dienst:** RDS · **Stichwörter:** rds, dump, import, migration, sql datei, pg_dump, psql, pg_restore, mysqldump, mysql, datenbank umziehen, daten laden, createdb, must be owner, access denied super

## Ziel
Die Datei `shop.sql` aus einer alten Datenbank liegt danach in `webshop-db`.

## Voraussetzungen
- DB `webshop-db`: [datenbank-multi-az-mit-secrets-manager.md](datenbank-multi-az-mit-secrets-manager.md).
- EC2-Instanz mit DB-Client in derselben VPC: [verbindung-von-ec2-testen.md](verbindung-von-ec2-testen.md). Ihre Rolle liest den Bucket: [Policy](../../Policy/ec2/ec2-rolle-s3-lesen.md).
- Client-Version gleich oder neuer als die der alten Datenbank.

## Schritte in der Konsole
Der Import selbst geht nur im Terminal.
1. S3 → Bucket `firma-reports` → **Create folder** `dump` → Ordner öffnen → **Upload** → `shop.sql`.
2. EC2 → Instanz → **Connect** → **Session Manager**.
3. Weiter mit CLI-Schritt 3.

## Schritte mit der CLI
**1. Dump auf dem alten Server erstellen**
```bash
# PostgreSQL
pg_dump --no-owner --no-privileges -d shop -f shop.sql

# MySQL (fragt das Passwort ab)
mysqldump -u root -p --databases shop --single-transaction \
  --routines=0 --triggers=0 --events=0 > shop.sql
```
**2. Über S3 auf die EC2-Instanz bringen**
```bash
BUCKET=firma-reports
aws s3 cp shop.sql s3://$BUCKET/dump/shop.sql     # auf dem alten Server
```
**3. Auf der EC2-Instanz importieren**

Zuerst Schritte 1 bis 4 aus [verbindung-von-ec2-testen.md](verbindung-von-ec2-testen.md) ausführen, sie setzen `HOST`, `DB_USER` und `DB_PW`.
```bash
BUCKET=firma-reports
cd /tmp
aws s3 cp s3://$BUCKET/dump/shop.sql .
```
PostgreSQL:
```bash
export PGPASSWORD="$DB_PW" PGSSLMODE=require
createdb -h $HOST -U $DB_USER shop
psql -h $HOST -U $DB_USER -d shop -v ON_ERROR_STOP=1 -f shop.sql
```
MySQL (`--databases` hat das `CREATE DATABASE` schon in den Dump geschrieben):
```bash
umask 077
printf '[client]\npassword="%s"\n' "$DB_PW" > ~/.my-rds.cnf
mysql --defaults-extra-file=$HOME/.my-rds.cnf -h $HOST -u $DB_USER < shop.sql
```
Triggers, Routinen und Events sind nicht im Dump. Von Hand nachziehen.

## Prüfen, ob es geht
```bash
# PostgreSQL
psql -h $HOST -U $DB_USER -d shop -c '\dt'

# MySQL
mysql --defaults-extra-file=$HOME/.my-rds.cnf -h $HOST -u $DB_USER -e 'SHOW TABLES IN shop;'
```
Erwartet: alle Tabellen. Dann in einer Tabelle `SELECT count(*)` mit der alten Datenbank vergleichen.

## Typische Fehler
- Verbindung hängt → `db-sg` lässt die Security Group der EC2-Instanz nicht herein.
- PostgreSQL `role "…" does not exist` oder `must be owner` → Dump ohne `--no-owner --no-privileges` erstellt.
- MySQL `ERROR 1227 (42000) … Access denied; you need (at least one of) the SUPER …` → `DEFINER` oder `SET @@GLOBAL` steht im Dump, diese Zeilen entfernen.
- PostgreSQL `database "shop" already exists` → `createdb` auslassen.
- `pg_restore: input file appears to be a text format dump` → für `.sql` `psql` nehmen, `pg_restore` nur für Dumps mit `-Fc`.

## Aufräumen
Die importierte Datenbank bleibt, sie ist das Ergebnis.
```bash
rm -f /tmp/shop.sql ~/.my-rds.cnf
unset PGPASSWORD PGSSLMODE DB_PW
aws s3 rm s3://$BUCKET/dump/shop.sql      # mit einer Rolle, die löschen darf
```

## Mehr dazu
- [AWS: PostgreSQL-Dump importieren](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/PostgreSQL.Procedural.Importing.EC2.html)
- [AWS: MySQL-Dump importieren](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/mysql-importing-data-external-database.html)
- [Snapshot nach dem Import](snapshot-und-restore.md)
