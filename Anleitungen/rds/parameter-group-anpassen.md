[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Parameter Group anlegen und Werte ändern

**Dienst:** RDS · **Stichwörter:** rds, parameter group, db parameter group, datenbank einstellung, max_connections, log_min_duration_statement, statisch, dynamisch, static, dynamic, pending-reboot, neustart, family, modify-db-parameter-group

## Ziel
Eigene Parameter Group an `webshop-db` hängen und zwei Werte ändern. Die Default-Gruppe lässt sich nicht ändern.

## Voraussetzungen
DB `webshop-db` ist **Available**: [datenbank-multi-az-mit-secrets-manager.md](datenbank-multi-az-mit-secrets-manager.md). Der Neustart unterbricht die Verbindungen kurz.

## Schritte in der Konsole
1. RDS → **Parameter groups** → **Create parameter group**.
2. Name `webshop-params`, Beschreibung, **Engine type** und **Parameter group family** passend zur DB → **Create**.
3. Gruppe öffnen → **Edit** → Parameter suchen, Wert ändern → **Save changes**.
4. **Databases** → `webshop-db` → **Modify**.
5. **DB parameter group**: `webshop-params` → **Continue** → **Apply immediately** → **Modify DB instance**.
6. `webshop-db` → **Actions** → **Reboot**. Ohne Neustart gilt die neue Gruppe nicht.

## Schritte mit der CLI
```bash
DB_ID=webshop-db
PG=webshop-params

# 1. Family passend zur Version der DB holen
read ENGINE VERSION <<< $(aws rds describe-db-instances --db-instance-identifier $DB_ID \
  --query 'DBInstances[0].[Engine,EngineVersion]' --output text)
FAMILY=$(aws rds describe-db-engine-versions --engine $ENGINE --engine-version $VERSION \
  --query 'DBEngineVersions[0].DBParameterGroupFamily' --output text)
echo $FAMILY

# 2. Gruppe anlegen
aws rds create-db-parameter-group --db-parameter-group-name $PG \
  --db-parameter-group-family $FAMILY --description "Webshop Einstellungen"

# 3. Dynamisch oder statisch? (Beispiel PostgreSQL)
aws rds describe-db-parameters --db-parameter-group-name $PG \
  --query "Parameters[?ParameterName=='max_connections' || ParameterName=='log_min_duration_statement'].[ParameterName,ApplyType]" \
  --output table

# 4. Werte setzen: dynamic = immediate, static = pending-reboot
aws rds modify-db-parameter-group --db-parameter-group-name $PG --parameters \
  "ParameterName=log_min_duration_statement,ParameterValue=1000,ApplyMethod=immediate" \
  "ParameterName=max_connections,ParameterValue=100,ApplyMethod=pending-reboot"

# 5. An die DB hängen
aws rds modify-db-instance --db-instance-identifier $DB_ID \
  --db-parameter-group-name $PG --apply-immediately
aws rds wait db-instance-available --db-instance-identifier $DB_ID

# 6. Neu starten, sobald hier "pending-reboot" steht
aws rds describe-db-instances --db-instance-identifier $DB_ID \
  --query 'DBInstances[0].DBParameterGroups' --output table
aws rds reboot-db-instance --db-instance-identifier $DB_ID
aws rds wait db-instance-available --db-instance-identifier $DB_ID
```

## Prüfen, ob es geht
```bash
aws rds describe-db-instances --db-instance-identifier $DB_ID \
  --query 'DBInstances[0].DBParameterGroups' --output table
# erwartet: webshop-params, Status in-sync
```
In der DB (PostgreSQL): `SHOW max_connections;` zeigt `100`.

## Typische Fehler
- Status bleibt `pending-reboot` → DB neu starten.
- Fehler beim Anhängen → Family passt nicht zur Version der DB, Schritt 1.
- Fehler beim Setzen eines Werts → statischer Parameter mit `ApplyMethod=immediate`, `pending-reboot` nehmen.
- Werte in der Default-Gruppe nicht änderbar → eigene Gruppe anlegen.

## Aufräumen
```bash
# Standardgruppe wieder anhängen, sonst lässt sich die eigene nicht löschen
aws rds modify-db-instance --db-instance-identifier $DB_ID \
  --db-parameter-group-name default.$FAMILY --apply-immediately
aws rds wait db-instance-available --db-instance-identifier $DB_ID
aws rds reboot-db-instance --db-instance-identifier $DB_ID
aws rds wait db-instance-available --db-instance-identifier $DB_ID
aws rds delete-db-parameter-group --db-parameter-group-name $PG
```

## Mehr dazu
- [AWS: Parameter ändern](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithParamGroups.Modifying.html)
- [AWS: Parameter Group anhängen](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithParamGroups.Associating.html)
- [Logs nach CloudWatch](logs-nach-cloudwatch-exportieren.md)
