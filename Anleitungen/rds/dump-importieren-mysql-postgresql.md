[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Dump in die Datenbank importieren (PostgreSQL und MySQL)

**Dienst:** RDS · **Stichwörter:** rds, dump, import, migration, sql datei, pg_dump, psql, pg_restore, mysqldump, mysql, datenbank umziehen, daten laden, createdb, must be owner, access denied super

## Ziel
Ein Dump ist eine Datenbank als Textdatei. Du lädst `shop.sql` in `webshop-db`.

## Voraussetzungen
- Datei `shop.sql` und ein S3-Bucket, z. B. `firma-reports`.
- [EC2-Instanz, die sich anmelden kann](verbindung-von-ec2-testen.md). Ihr `psql` ist nicht älter als die alte Datenbank.

## Schritte in der Konsole
Der Import selbst geht nur im Terminal.
1. Fehlt der Dump noch? Auf dem alten Server erstellen:
```bash
pg_dump --no-owner --no-privileges -d shop -f shop.sql
```
2. S3 → `firma-reports` → **Upload** → `shop.sql`.
3. Datei wählen → **Object actions** → **Share with a presigned URL** → 10 Minuten. Der Link ist kopiert.
4. EC2 → Instanz → **Connect** → **Session Manager** → **Connect**.
5. Link und Endpoint einsetzen, ausführen, Passwort eingeben:
```bash
cd /tmp
curl -o shop.sql 'LINK-AUS-S3'
HOST=webshop-db.xxxxxxxx.eu-central-1.rds.amazonaws.com
export PGSSLMODE=require
createdb -h $HOST -U dbadmin shop
psql -h $HOST -U dbadmin -d shop -v ON_ERROR_STOP=1 -f shop.sql
```

## Andere Werte in der Aufgabe?
Bei MySQL: Dump erstellen, dann in Schritt 5 statt `createdb` und `psql` den zweiten Befehl nehmen.
```bash
mysqldump -u root -p --databases shop --single-transaction --routines=0 --triggers=0 --events=0 > shop.sql
mysql -h $HOST -u dbadmin -p < shop.sql
```
Trigger, Routinen und Events sind nicht dabei. Von Hand nachtragen.

## Prüfen
Alle Tabellen erscheinen:
```bash
psql -h $HOST -U dbadmin -d shop -c '\dt'
mysql -h $HOST -u dbadmin -p -e 'SHOW TABLES IN shop;'    # MySQL
```

## Typische Fehler
- Verbindung hängt → `db-sg` erlaubt die Security Group des Servers nicht.
- `must be owner` oder `role … does not exist` → Dump ohne `--no-owner --no-privileges` erstellt.
- MySQL `ERROR 1227` → Zeilen mit `DEFINER` oder `SET @@GLOBAL` aus dem Dump löschen.
- `text format dump` → für `.sql` `psql` nehmen, `pg_restore` nur für Dumps mit `-Fc`.

## Aufräumen
`rm /tmp/shop.sql` auf dem Server, Datei im Bucket löschen. Datenbank und Server kosten laufend.

## Mehr dazu
[RDS einfach erklärt](einfach-erklaert.md) · [Snapshot nach dem Import](snapshot-und-restore.md) · [AWS: PostgreSQL-Dump](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/PostgreSQL.Procedural.Importing.EC2.html) · [AWS: MySQL-Dump](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/mysql-importing-data-external-database.html)
