[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Mit IAM statt Passwort an der Datenbank anmelden

**Dienst:** RDS · **Stichwörter:** rds, iam authentication, iam db auth, ohne passwort, token, rds-db:connect, rds_iam, AWSAuthenticationPlugin, generate-db-auth-token, PAM authentication failed

## Ziel
Ein Server meldet sich ohne festes Passwort an. Seine IAM-Rolle (Rechte in AWS) holt ein Token, das 15 Minuten gilt.

## Voraussetzungen
- [Datenbank](datenbank-multi-az-mit-secrets-manager.md) mit `webshop`.
- EC2-Instanz mit [Rolle](../iam/rolle-fuer-ec2-mit-instance-profile.md) `report-ec2-rolle`, die [die Datenbank erreicht](verbindung-von-ec2-testen.md).

## Schritte in der Konsole
1. RDS → `webshop-db` → **Modify** → **Database authentication**: **Password and IAM database authentication**.
2. **Continue** → **Apply immediately** → **Modify DB instance**.
3. Reiter **Configuration** → **Resource ID** (`db-…`) kopieren.
4. IAM → **Roles** → `report-ec2-rolle` → **Add permissions** → **Create inline policy** → **JSON**. Resource ID und Konto einsetzen:
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "rds-db:connect",
    "Resource": "arn:aws:rds-db:eu-central-1:111122223333:dbuser:db-ABCDEFGHIJKL/app_user"
  }]
}
```
5. **Next** → Name `rds-connect` → **Create policy**.
6. [Als `dbadmin` anmelden](verbindung-von-ec2-testen.md), ohne `-c 'SELECT 1;'`, und ausführen:
```sql
CREATE USER app_user;
GRANT rds_iam TO app_user;
```
7. Auf dem Server anmelden. Das Token gibt es nur per Befehl:
```bash
HOST=webshop-db.xxxxxxxx.eu-central-1.rds.amazonaws.com
curl -sO https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem
export PGPASSWORD=$(aws rds generate-db-auth-token --hostname $HOST --port 5432 --region eu-central-1 --username app_user)
psql "host=$HOST port=5432 dbname=webshop user=app_user sslmode=verify-full sslrootcert=global-bundle.pem" -c 'SELECT current_user;'
```

## Andere Werte in der Aufgabe?
MySQL: Port 3306. Schritt 6 und 7 werden so:
```sql
CREATE USER 'app_user' IDENTIFIED WITH AWSAuthenticationPlugin AS 'RDS';
GRANT SELECT ON webshop.* TO 'app_user'@'%';
```
```bash
TOKEN=$(aws rds generate-db-auth-token --hostname $HOST --port 3306 --region eu-central-1 --username app_user)
mysql -h $HOST -P 3306 --ssl-ca=global-bundle.pem --enable-cleartext-plugin -u app_user --password=$TOKEN
```

## Prüfen
Die Abfrage zeigt `app_user`, ohne Passwortfrage.

## Typische Fehler
- `PAM authentication failed` → Resource ID, Benutzername oder `GRANT rds_iam` falsch.
- Token abgelehnt → älter als 15 Minuten, oder nicht der RDS-Endpoint als Name benutzt.
- `dbadmin` kommt nicht mehr hinein → er hat `rds_iam` bekommen. Nur `app_user` geben.

## Aufräumen
Policy `rds-connect` löschen, `DROP USER app_user;`, in RDS wieder **Password authentication** wählen. Die Datenbank kostet weiter.

## Mehr dazu
[RDS einfach erklärt](einfach-erklaert.md) · [Policy: rds-db:connect](../../Policy/rds/rds-iam-auth.md) · [AWS: Einschalten](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.Enabling.html) · [AWS: Benutzer anlegen](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.DBAccounts.html)
