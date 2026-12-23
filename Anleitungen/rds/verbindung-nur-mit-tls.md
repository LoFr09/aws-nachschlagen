[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Datenbank nur mit TLS erlauben

**Dienst:** RDS · **Stichwörter:** rds, tls, ssl, verschlüsselte verbindung, encryption in transit, rds.force_ssl, require_secure_transport, sslmode, verify-full, global-bundle.pem, zertifikat, no pg_hba.conf entry, error 3159

## Ziel
`webshop-db` lehnt unverschlüsselte Verbindungen ab, und der Client prüft das Zertifikat der DB.

Standard: PostgreSQL ab Version 15 und MySQL 9.7 erzwingen TLS schon. Bei älteren Versionen selbst einschalten.

## Voraussetzungen
- DB `webshop-db` mit eigener Parameter Group `webshop-params`: [parameter-group-anpassen.md](parameter-group-anpassen.md).
- EC2-Instanz mit DB-Client: [verbindung-von-ec2-testen.md](verbindung-von-ec2-testen.md).

## Schritte in der Konsole
1. RDS → **Parameter groups** → `webshop-params` → **Edit**.
2. PostgreSQL: `rds.force_ssl` auf `1`. MySQL: `require_secure_transport` auf `1`.
3. **Save changes**.
4. Zeigt die DB unter **Configuration** danach **pending-reboot**: **Actions** → **Reboot**.

## Schritte mit der CLI
```bash
DB_ID=webshop-db
PG=webshop-params
PARAMETER=rds.force_ssl            # MySQL: require_secure_transport

# 1. Aktueller Wert
aws rds describe-db-parameters --db-parameter-group-name $PG \
  --query "Parameters[?ParameterName=='$PARAMETER'].[ParameterValue,ApplyType]" --output text

# 2. Einschalten
aws rds modify-db-parameter-group --db-parameter-group-name $PG \
  --parameters "ParameterName=$PARAMETER,ParameterValue=1,ApplyMethod=immediate"

# 3. Status ansehen, bei "pending-reboot" neu starten
aws rds describe-db-instances --db-instance-identifier $DB_ID \
  --query 'DBInstances[0].DBParameterGroups' --output table
# aws rds reboot-db-instance --db-instance-identifier $DB_ID
```

## Prüfen, ob es geht
Auf der EC2-Instanz. Zuerst Schritte 1 bis 4 aus [verbindung-von-ec2-testen.md](verbindung-von-ec2-testen.md) ausführen, sie setzen `HOST`, `DB_USER` und `DB_PW`.
```bash
curl -sO https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem
export PGPASSWORD="$DB_PW"

# Mit TLS und Zertifikatsprüfung: klappt, ssl = t
psql "host=$HOST port=5432 dbname=webshop user=$DB_USER sslmode=verify-full sslrootcert=global-bundle.pem" \
  -c 'SELECT ssl, version FROM pg_stat_ssl WHERE pid = pg_backend_pid();'

# Ohne TLS: muss scheitern mit "no pg_hba.conf entry ... "
psql "host=$HOST port=5432 dbname=webshop user=$DB_USER sslmode=disable" -c 'SELECT 1;'
unset PGPASSWORD
```
MySQL: Verbindung ohne TLS endet mit `Error 3159 ... insecure transport are prohibited`. Mit TLS (Client von MySQL, fragt das Passwort ab):
```bash
mysql -h $HOST -P 3306 -u $DB_USER -p --ssl-ca=global-bundle.pem --ssl-mode=VERIFY_IDENTITY \
  -e "SHOW STATUS LIKE 'Ssl_cipher';"
```
Beim MariaDB-Client heisst die Option `--ssl` statt `--ssl-mode=…`.

## Typische Fehler
- Unverschlüsselt geht immer noch → DB nutzt noch die Default-Gruppe oder wartet auf den Neustart.
- `certificate verify failed` → `global-bundle.pem` fehlt oder der Pfad stimmt nicht.
- `verify-full` scheitert am Namen → eigener DNS-Name oder IP benutzt, den RDS-Endpoint nehmen.
- App kommt nicht mehr hinein → sie verbindet ohne TLS, im Verbindungsstring einschalten.

## Aufräumen
```bash
# Zurück auf den Standardwert der Version
aws rds reset-db-parameter-group --db-parameter-group-name $PG \
  --parameters "ParameterName=$PARAMETER,ApplyMethod=immediate"
```

## Mehr dazu
- [AWS: TLS mit RDS und Zertifikate](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html)
- [AWS: TLS bei PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/PostgreSQL.Concepts.General.SSL.html)
- [AWS: TLS bei MySQL erzwingen](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/mysql-ssl-connections.require-ssl.html)
