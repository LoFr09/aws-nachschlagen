[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Verbindung von EC2 zur RDS-Datenbank testen

**Dienst:** RDS · **Stichwörter:** rds, verbindung testen, connect, ec2, psql, mysql client, endpoint, port 5432, port 3306, secrets manager, get-secret-value, session manager, timeout, security group, verification

## Ziel
Von einer EC2-Instanz in derselben VPC beweisen, dass die DB erreichbar ist und eine Abfrage beantwortet, mit dem Passwort aus Secrets Manager.

## Voraussetzungen
- DB `webshop-db` available, siehe [datenbank-multi-az-mit-secrets-manager.md](datenbank-multi-az-mit-secrets-manager.md).
- EC2-Instanz in der VPC, deren Security Group `app-sg` ist (die SG, die in `db-sg` als Quelle steht), siehe [db-subnet-group-und-security-group.md](db-subnet-group-und-security-group.md).
- Zugang zur Instanz ohne SSH: [../ssm/session-manager-statt-ssh.md](../ssm/session-manager-statt-ssh.md).
- Instanz-Rolle mit `secretsmanager:GetSecretValue` auf das DB-Secret (bei eigenem KMS-Key auch `kms:Decrypt`), siehe [../iam/rolle-fuer-ec2-mit-instance-profile.md](../iam/rolle-fuer-ec2-mit-instance-profile.md). Liegt die Instanz in einem privaten Subnetz ohne NAT, braucht es einen VPC Endpoint für Secrets Manager, siehe [../vpc/vpc-endpoints-s3-und-ssm.md](../vpc/vpc-endpoints-s3-und-ssm.md).

## Schritte in der Konsole
1. RDS → Databases → `webshop-db` → Connectivity & security: Endpoint und Port abschreiben. Unter Configuration: Master Credentials ARN.
2. EC2 → Instanz → Connect → Session Manager → Connect.
3. In der Sitzung die Befehle aus dem CLI-Teil ab Schritt 2 ausführen.

## Schritte mit der CLI
```bash
# 1. Auf dem Laptop: Endpoint und Secret-ARN holen
aws rds describe-db-instances --db-instance-identifier webshop-db \
  --query 'DBInstances[0].[Endpoint.Address,Endpoint.Port,MasterUserSecret.SecretArn]' --output text

# --- ab hier auf der EC2-Instanz (Session Manager) ---
HOST=webshop-db.xxxxxxxx.eu-central-1.rds.amazonaws.com
PORT=5432        # MySQL: 3306
SECRET_ARN='arn:aws:secretsmanager:eu-central-1:111122223333:secret:rds!db-...'
# Einfache Anfuehrungszeichen wegen dem "!" im Namen

# 2. Netzwerk: antwortet der Port? (ohne Client, nur bash)
timeout 3 bash -c "</dev/tcp/$HOST/$PORT" && echo "Port offen" || echo "Port zu oder Timeout"

# 3. Zugangsdaten aus dem Secret in Variablen lesen, ohne sie auszugeben
SECRET_JSON=$(aws secretsmanager get-secret-value --secret-id "$SECRET_ARN" \
  --region eu-central-1 --query SecretString --output text)
DB_USER=$(python3 -c 'import json,sys; print(json.loads(sys.argv[1])["username"])' "$SECRET_JSON")
DB_PW=$(python3 -c 'import json,sys; print(json.loads(sys.argv[1])["password"])' "$SECRET_JSON")

# 4. Client installieren. Paketnamen auf der Instanz suchen:
dnf search postgresql 2>/dev/null | head     # bzw.: dnf search mariadb
# sudo dnf install -y <paketname-aus-der-suche>

# 5a. PostgreSQL: echte Abfrage
PGPASSWORD="$DB_PW" psql "host=$HOST port=$PORT user=$DB_USER dbname=webshop sslmode=require" -c 'SELECT 1;'

# 5b. MySQL: Passwort ueber eine kurzlebige Datei mit Rechten 600, nicht auf der Befehlszeile
umask 077
printf '[client]\npassword=%s\n' "$DB_PW" > ~/.my-rds.cnf
mysql --defaults-extra-file=$HOME/.my-rds.cnf -h "$HOST" -P "$PORT" -u "$DB_USER" -e 'SELECT 1;'
rm -f ~/.my-rds.cnf

unset DB_PW SECRET_JSON
```

## Prüfen, ob es geht
- Schritt 2 zeigt «Port offen».
- Schritt 5 zeigt eine Ergebniszeile mit `1`.
- Gegenprobe von aussen (Laptop): `timeout 3 bash -c "</dev/tcp/$HOST/5432"` scheitert, weil die DB nicht öffentlich ist. Das ist richtig so.

## Typische Fehler
- Timeout in Schritt 2 → Security Group lässt nicht durch (Quelle in `db-sg` ist nicht die SG der Instanz) oder Instanz in einer anderen VPC → SG-Regel und VPC prüfen. Timeout heisst Firewall.
- «Connection refused» → Port falsch (5432 vs. 3306) → Port aus `describe-db-instances` nehmen.
- Hostname löst nicht auf → Endpoint falsch kopiert → Endpoint neu holen. Nach einem Restore hat die neue DB einen neuen Endpoint.
- `get-secret-value` scheitert mit AccessDenied → Instanz-Rolle fehlt `secretsmanager:GetSecretValue` oder `kms:Decrypt` → Rolle ergänzen, die Meldung nennt die fehlende Action.
- `get-secret-value` hängt → privates Subnetz ohne NAT und ohne Secrets-Manager-Endpoint → Endpoint anlegen.
- Passwort falsch, obwohl frisch aus dem Secret → das Secret wurde gerade rotiert und die Verbindung nutzt den alten Wert → Secret neu lesen.
- `bash: !db-...: event not found` → `!` in doppelten Anführungszeichen → Secret-ARN in einfache Anführungszeichen.

## Aufräumen
`~/.my-rds.cnf` ist in Schritt 5b schon gelöscht. Shell schliessen, dann sind die Variablen weg. Instanz und DB wie in den jeweiligen Anleitungen löschen.

## Passende Policys
- [../../Policy/secrets-ssm-kms/secret-lesen.md](../../Policy/secrets-ssm-kms/secret-lesen.md)
- [../../Policy/secrets-ssm-kms/kms-key-nutzen.md](../../Policy/secrets-ssm-kms/kms-key-nutzen.md)
- [../../Policy/ec2/ec2-ssm-session-manager.md](../../Policy/ec2/ec2-ssm-session-manager.md)
- [../../Policy/vertrauen/trust-ec2.md](../../Policy/vertrauen/trust-ec2.md)
- [../../Policy/rds/rds-iam-auth.md](../../Policy/rds/rds-iam-auth.md)
