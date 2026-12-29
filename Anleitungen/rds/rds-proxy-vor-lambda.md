[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# RDS Proxy zwischen Lambda und Datenbank

**Dienst:** RDS · **Stichwörter:** rds proxy, lambda, connection pool, verbindungen, too many connections, remaining connection slots, create-db-proxy, register-db-proxy-targets, iam auth, PENDING_PROXY_CAPACITY, rds-db:connect, pg8000

## Ziel
Viele Lambdas öffnen zu viele Verbindungen. Der Proxy (Vermittler) teilt wenige auf.

## Voraussetzungen
[PostgreSQL-Datenbank](datenbank-multi-az-mit-secrets-manager.md) mit Passwort im Secrets Manager.

## Schritte in der Konsole
1. VPC → **Security groups**: `lambda-sg` und `proxy-sg` anlegen.
2. Port 5432 eingehend erlauben: in `proxy-sg` von `lambda-sg`, in `db-sg` von `proxy-sg`.
3. RDS → **Proxies** → **Create proxy** → **PostgreSQL**, Name `webshop-proxy`, Datenbank `webshop-db`.
4. Secret `rds!db-…` wählen, neue IAM role anlegen.
5. **IAM authentication** **Required**, **Require Transport Layer Security** an.
6. Nur zwei private Subnetze, `proxy-sg` → **Create proxy**. Endpoint und `prx-…` (Ende der ARN) kopieren.
7. Paket in CloudShell bauen, dann **Actions** → **Download file** → `paket.zip`:
```bash
mkdir -p paket && cat > paket/lambda_function.py <<'PY'
import os, ssl, boto3
import pg8000.native

def lambda_handler(event, context):
    host, user = os.environ["DB_HOST"], os.environ["DB_USER"]
    token = boto3.client("rds").generate_db_auth_token(DBHostname=host, Port=5432, DBUsername=user)
    con = pg8000.native.Connection(user, host=host, port=5432, database=os.environ["DB_NAME"],
                                   password=token, ssl_context=ssl.create_default_context())
    try:
        return {"zeit": str(con.run("SELECT now()")[0][0])}
    finally:
        con.close()
PY
python3 -m pip install --target paket pg8000
(cd paket && python3 -m zipfile -c ../paket.zip *)
```
8. [Lambda](../lambda/funktion-mit-eigener-rolle-erstellen.md) `db-abfrage` mit Python anlegen → **Code** → **Upload from** → **.zip file**.
9. Der Rolle `AWSLambdaVPCAccessExecutionRole` und diese Policy geben:
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "rds-db:connect",
    "Resource": "arn:aws:rds-db:eu-central-1:111122223333:dbuser:prx-0123456789abcdef0/dbadmin"
  }]
}
```
10. **Configuration** → **VPC**: private Subnetze, `lambda-sg`.
11. **Environment variables**: `DB_HOST` = Proxy-Endpoint, `DB_USER` = `dbadmin`, `DB_NAME` = `webshop`. Timeout 15 Sekunden.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| MySQL | Engine MySQL, Port 3306, anderes Python-Paket |
| nur verbinden | RDS → **Actions** → **Set up Lambda connection** macht Netz und Proxy |

## Prüfen
Proxy ist **Available**. Lambda → **Test** zeigt `{"zeit": "…"}`.

## Typische Fehler
- Timeout → Regel in `proxy-sg` oder `db-sg` fehlt, oder `DB_HOST` ist falsch.
- Anmeldung abgelehnt → in die Policy gehört `prx-…`.

## Aufräumen
Lambda, Proxy (kostet laufend), Regel in `db-sg`, `proxy-sg`. `lambda-sg` geht erst nach bis zu 20 Minuten weg, dann die Rollen.

## Mehr dazu
[RDS einfach erklärt](einfach-erklaert.md) · [Lambda in der VPC](../lambda/lambda-in-vpc.md) · [AWS: Proxy anlegen](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy-creating.html) · [Verbinden](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy-connecting.html)
