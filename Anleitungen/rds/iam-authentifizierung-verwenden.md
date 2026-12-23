[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Mit IAM statt Passwort an der Datenbank anmelden

**Dienst:** RDS · **Stichwörter:** rds, iam authentication, iam db auth, ohne passwort, token, rds-db:connect, rds_iam, AWSAuthenticationPlugin, generate-db-auth-token, PAM authentication failed

## Ziel
Eine EC2-Instanz meldet sich als `app_user` mit einem IAM-Token an `webshop-db` an. Ein Token gilt 15 Minuten.

## Voraussetzungen
- PostgreSQL-DB `webshop-db`, Datenbank `webshop`: [datenbank-multi-az-mit-secrets-manager.md](datenbank-multi-az-mit-secrets-manager.md).
- EC2-Instanz mit Rolle `report-ec2-rolle` ([anlegen](../iam/rolle-fuer-ec2-mit-instance-profile.md)), die die DB erreicht und einen DB-Client hat: [verbindung-von-ec2-testen.md](verbindung-von-ec2-testen.md).

## Schritte in der Konsole
1. RDS → **Databases** → `webshop-db` → **Modify**.
2. **Database authentication**: **Password and IAM database authentication**.
3. **Continue** → **Apply immediately** → **Modify DB instance**.
4. Tab **Configuration** → **Resource ID** (`db-…`) abschreiben.
5. IAM → **Roles** → `report-ec2-rolle` → **Add permissions** → **Create inline policy** → **JSON**. Policy aus CLI-Schritt 2 mit deiner Resource ID einfügen.
6. Weiter mit CLI-Schritt 3 (DB-Benutzer anlegen).

## Schritte mit der CLI
```bash
DB_ID=webshop-db

# 1. IAM-Anmeldung einschalten
aws rds modify-db-instance --db-instance-identifier $DB_ID \
  --enable-iam-database-authentication --apply-immediately
aws rds wait db-instance-available --db-instance-identifier $DB_ID

# 2. Rolle darf sich als app_user anmelden
RES_ID=$(aws rds describe-db-instances --db-instance-identifier $DB_ID \
  --query 'DBInstances[0].DbiResourceId' --output text)
cat > rds-connect.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "rds-db:connect",
      "Resource": "arn:aws:rds-db:eu-central-1:111122223333:dbuser:$RES_ID/app_user"
    }
  ]
}
EOF
aws iam put-role-policy --role-name report-ec2-rolle \
  --policy-name rds-connect --policy-document file://rds-connect.json
```
3\. Als Master-Benutzer an der DB anmelden ([so geht es](verbindung-von-ec2-testen.md)) und den Benutzer anlegen.

PostgreSQL:
```sql
CREATE USER app_user;
GRANT rds_iam TO app_user;
```
MySQL:
```sql
CREATE USER 'app_user' IDENTIFIED WITH AWSAuthenticationPlugin AS 'RDS';
GRANT SELECT ON webshop.* TO 'app_user'@'%';
```
4\. Auf der EC2-Instanz mit Token anmelden:
```bash
HOST=webshop-db.xxxxxxxx.eu-central-1.rds.amazonaws.com   # Endpoint der DB
curl -sO https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem

export PGPASSWORD=$(aws rds generate-db-auth-token --hostname $HOST --port 5432 \
  --region eu-central-1 --username app_user)
psql "host=$HOST port=5432 dbname=webshop user=app_user sslmode=verify-full sslrootcert=global-bundle.pem" \
  -c 'SELECT current_user;'

# MySQL:
# TOKEN=$(aws rds generate-db-auth-token --hostname $HOST --port 3306 --region eu-central-1 --username app_user)
# mysql -h $HOST -P 3306 --ssl-ca=global-bundle.pem --enable-cleartext-plugin -u app_user --password=$TOKEN
```

## Prüfen, ob es geht
```bash
aws rds describe-db-instances --db-instance-identifier $DB_ID \
  --query 'DBInstances[0].IAMDatabaseAuthenticationEnabled'
# erwartet: true
```
Die Abfrage auf der EC2-Instanz zeigt `app_user`, ohne dass du ein Passwort eingibst.

## Typische Fehler
- `PAM authentication failed` → Policy fehlt, falsche Resource ID, `GRANT rds_iam` fehlt, oder der Benutzername stimmt nicht genau (Gross/Klein).
- In der Policy steht `webshop-db` oder `rds:` → richtig ist `rds-db:connect` und die ID `db-…`.
- Token abgelehnt nach einer Pause → älter als 15 Minuten, neu erzeugen.
- Frisches Token abgelehnt → eigener DNS-Name benutzt, nur der RDS-Endpoint geht.
- Master-Benutzer kommt mit Passwort nicht mehr hinein → er hat `rds_iam` bekommen, die Rolle nur `app_user` geben.

## Aufräumen
```bash
aws iam delete-role-policy --role-name report-ec2-rolle --policy-name rds-connect
aws rds modify-db-instance --db-instance-identifier $DB_ID \
  --no-enable-iam-database-authentication --apply-immediately
```
In der DB: `DROP USER app_user;`

## Mehr dazu
- [AWS: IAM-Anmeldung einschalten](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.Enabling.html)
- [AWS: DB-Benutzer für IAM](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.DBAccounts.html)
- [Policy: rds-db:connect](../../Policy/rds/rds-iam-auth.md)
