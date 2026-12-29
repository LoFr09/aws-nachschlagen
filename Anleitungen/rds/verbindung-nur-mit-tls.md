[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Datenbank nur mit TLS erlauben

**Dienst:** RDS · **Stichwörter:** rds, tls, ssl, verschlüsselte verbindung, encryption in transit, rds.force_ssl, require_secure_transport, sslmode, verify-full, global-bundle.pem, zertifikat, no pg_hba.conf entry, error 3159

## Ziel
TLS verschlüsselt den Weg zur Datenbank. Danach lehnt `webshop-db` jede unverschlüsselte Verbindung ab.

PostgreSQL ab Version 15 und MySQL 9.7 machen das schon von selbst.

## Voraussetzungen
- [Eigene Parameter Group](parameter-group-anpassen.md) `webshop-params` an der Datenbank.
- [EC2-Instanz mit `psql`](verbindung-von-ec2-testen.md).

## Schritte in der Konsole
1. RDS → **Parameter groups** → `webshop-params` → **Edit**.
2. `rds.force_ssl` suchen, Wert `1` → **Save changes**.
3. `webshop-db` → **Configuration**. Steht dort **pending-reboot**: **Actions** → **Reboot**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| MySQL | `require_secure_transport` = `1` |
| Client prüft das Zertifikat | `sslmode=verify-full` wie unten |
| Daten auf der Platte verschlüsseln | [das ist etwas anderes](verschluesselung-nachtraeglich-einschalten.md) |

## Prüfen
Auf der EC2-Instanz, mit deinem Endpoint:
```bash
HOST=webshop-db.xxxxxxxx.eu-central-1.rds.amazonaws.com
curl -sO https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem

# Mit TLS: klappt
psql "host=$HOST dbname=webshop user=dbadmin sslmode=verify-full sslrootcert=global-bundle.pem" -c 'SELECT 1;'

# Ohne TLS: muss scheitern mit "no pg_hba.conf entry"
psql "host=$HOST dbname=webshop user=dbadmin sslmode=disable" -c 'SELECT 1;'
```
MySQL mit TLS: `mysql -h $HOST -u dbadmin -p --ssl-ca=global-bundle.pem`. Ohne TLS kommt `Error 3159`.

## Typische Fehler
- Ohne TLS geht es immer noch → Neustart fehlt, oder die Default-Gruppe hängt noch an der Datenbank.
- `certificate verify failed` → `global-bundle.pem` fehlt im Ordner.
- `verify-full` scheitert am Namen → den RDS-Endpoint nehmen, keine IP.
- App kommt nicht mehr hinein → in der App TLS einschalten.

## Aufräumen
Parameter Group → **Edit** → `rds.force_ssl` wählen → **Reset**. Datenbank und EC2-Instanz kosten laufend.

## Mehr dazu
[RDS einfach erklärt](einfach-erklaert.md) · [AWS: TLS mit RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html) · [AWS: PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/PostgreSQL.Concepts.General.SSL.html) · [AWS: MySQL](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/mysql-ssl-connections.require-ssl.html)
