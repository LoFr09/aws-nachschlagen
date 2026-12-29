[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Verbindung von EC2 zur RDS-Datenbank testen

**Dienst:** RDS · **Stichwörter:** rds, verbindung testen, connect, ec2, psql, mysql client, endpoint, port 5432, port 3306, secrets manager, get-secret-value, session manager, timeout, security group, verification

## Ziel
Du meldest dich von einem Server an der Datenbank an. So beweist du, dass Netzwerk und Passwort stimmen.

## Voraussetzungen
- [Datenbank](datenbank-multi-az-mit-secrets-manager.md), Status **Available**.
- EC2-Instanz in derselben VPC mit [`app-sg`](db-subnet-group-und-security-group.md) und Zugang über [Session Manager](../ssm/session-manager-statt-ssh.md).
- Zum Installieren braucht der Server Internet (NAT).

## Schritte in der Konsole
1. RDS → `webshop-db` → **Connectivity & security**: Endpoint und Port kopieren.
2. Secrets Manager → Secret `rds!db-…` → **Retrieve secret value**: Passwort kopieren.
3. EC2 → Instanz → **Connect** → **Session Manager** → **Connect**.
4. Endpoint einsetzen und ausführen. Das Passwort einfügen, wenn danach gefragt wird:
```bash
HOST=webshop-db.xxxxxxxx.eu-central-1.rds.amazonaws.com
timeout 3 bash -c "</dev/tcp/$HOST/5432" && echo offen || echo zu

sudo dnf install -y postgresql15
psql "host=$HOST port=5432 user=dbadmin dbname=webshop sslmode=require" -c 'SELECT 1;'
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| MySQL | Port 3306, `sudo dnf install -y mariadb105`, dann `mysql -h $HOST -u dbadmin -p` |
| Verbindung automatisch einrichten | RDS → **Actions** → **Set up EC2 connection** |
| kein Server vorhanden | CloudShell → **+** → **Create VPC environment** mit privatem Subnetz und `app-sg`. `psql` ist schon da |

## Prüfen
Zuerst kommt `offen`, dann eine Zeile mit `1`.

## Typische Fehler
- `zu` → `db-sg` erlaubt `app-sg` nicht, falscher Port oder andere VPC.
- Name nicht gefunden → Endpoint falsch kopiert.
- Passwort falsch → im Secret neu holen, es wird regelmässig gewechselt.
- Installation hängt → Server hat kein Internet.

## Aufräumen
Sitzung schliessen. EC2-Instanz und Datenbank löschen, wenn du sie nicht mehr brauchst. Beide kosten laufend.

## Mehr dazu
[RDS einfach erklärt](einfach-erklaert.md) · [Secret auf EC2 lesen](../secrets-manager/secret-auf-ec2-lesen.md) · [AWS: Mit PostgreSQL verbinden](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ConnectToPostgreSQLInstance.html)
