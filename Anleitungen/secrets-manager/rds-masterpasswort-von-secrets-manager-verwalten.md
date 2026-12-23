[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# RDS-Masterpasswort von Secrets Manager verwalten und rotieren lassen

**Dienst:** Secrets Manager, RDS · **Stichwörter:** rds, masterpasswort, master user password, manage master credentials in aws secrets manager, manage-master-user-password, managed rotation, rotation rds, rotate-master-user-password, secret kms key, rds!db, rotationsplan, schedule expression

## Ziel

RDS erzeugt das Masterpasswort selbst, legt es als Secret in Secrets Manager ab, verschlüsselt es mit deinem eigenen KMS-Key und rotiert es automatisch. Niemand tippt ein Passwort.

## Voraussetzungen

- Eigener KMS-Key, wenn verlangt: [../kms/eigenen-key-mit-alias-und-rotation.md](../kms/eigenen-key-mit-alias-und-rotation.md).
- VPC mit privaten Subnetzen, DB Subnet Group und Security Group für die DB (siehe Anleitungen unter `../vpc/` und `../rds/`).
- Wer das anlegt, braucht laut AWS zusätzlich `kms:DescribeKey`, `secretsmanager:CreateSecret`, `secretsmanager:TagResource`, bei eigenem Key auch `kms:Decrypt`, `kms:GenerateDataKey`, `kms:CreateGrant`.

Laut AWS geht diese Verwaltung nicht zusammen mit Read Replicas (ausser SQL Server und Db2), Blue/Green Deployments und RDS Custom.

## Schritte in der Konsole

Beim Anlegen der DB:

1. RDS → **Create database**, die DB wie gefordert einstellen.
2. Unter **Credential settings** **Manage master credentials in AWS Secrets Manager** wählen.
3. Beim Key für das Secret **aktiv den eigenen Key wählen** (z. B. `report-key`). Das lässt sich laut AWS später nicht mehr ändern.
4. Getrennt davon bei der Storage-Verschlüsselung ebenfalls den eigenen Key wählen, sonst bleibt `aws/rds`.
5. DB anlegen.

Bei einer bestehenden DB: DB → **Modify** → unter **Settings** **Manage master credentials in AWS Secrets Manager** wählen → auf der Bestätigungsseite **Apply immediately**.

Secret-ARN finden: DB öffnen, Reiter **Configuration**, Feld **Master Credentials ARN**. Der Link **Manage in Secrets Manager** führt zum Secret.

Rotationsplan ändern: das Secret in Secrets Manager öffnen, bei **Rotation schedule** den Plan eintragen (Expression Builder oder `rate()`/`cron()`), **Save**. Standard laut AWS: alle sieben Tage.

## Schritte mit der CLI

```bash
# 1. Neue DB, Passwort von RDS verwaltet, Secret mit eigenem Key, Storage mit eigenem Key
aws rds create-db-instance \
  --db-instance-identifier bestellungen-db \
  --engine mysql \
  --db-instance-class db.t3.micro \
  --allocated-storage 20 \
  --master-username admin \
  --manage-master-user-password \
  --master-user-secret-kms-key-id alias/report-key \
  --storage-encrypted \
  --kms-key-id alias/report-key \
  --db-subnet-group-name bestellungen-subnets \
  --vpc-security-group-ids sg-0123456789abcdef0 \
  --no-publicly-accessible

aws rds wait db-instance-available --db-instance-identifier bestellungen-db

# 2. Bestehende DB umstellen
# aws rds modify-db-instance --db-instance-identifier bestellungen-db \
#   --manage-master-user-password --master-user-secret-kms-key-id alias/report-key --apply-immediately

# 3. Secret-ARN holen
SECRET_ARN=$(aws rds describe-db-instances --db-instance-identifier bestellungen-db \
  --query 'DBInstances[0].MasterUserSecret.SecretArn' --output text)
echo "$SECRET_ARN"   # arn:aws:secretsmanager:eu-central-1:111122223333:secret:rds!db-...

# 4. Rotationsplan aendern (Beispiel: alle 30 Tage)
aws secretsmanager rotate-secret \
  --secret-id "$SECRET_ARN" \
  --rotation-rules '{"ScheduleExpression": "rate(30 days)"}'

# 5. Sofort rotieren (ueber RDS, apply-immediately ist Pflicht)
aws rds modify-db-instance \
  --db-instance-identifier bestellungen-db \
  --rotate-master-user-password \
  --apply-immediately
```

Wichtig: `rotate-secret` ohne `--no-rotate-immediately` startet laut CLI-Hilfe sofort eine Rotation. Das ist bei einem neuen Plan meist in Ordnung.

## Prüfen, ob es geht

```bash
aws rds describe-db-instances --db-instance-identifier bestellungen-db \
  --query 'DBInstances[0].MasterUserSecret'
# erwartet: SecretArn, "SecretStatus": "active", KmsKeyId = ARN deines eigenen Keys

aws secretsmanager describe-secret --secret-id "$SECRET_ARN" \
  --query '[RotationEnabled,RotationRules,KmsKeyId]'
# erwartet: true, der gesetzte Plan, dein Key
```

Mögliche Werte von `SecretStatus` laut AWS: `creating`, `active`, `rotating`, `impaired`.

## Typische Fehler

- Secret mit `aws/secretsmanager` verschlüsselt statt mit eigenem Key → beim Anlegen Standard stehen gelassen. Laut AWS lässt sich dieser Key danach nicht mehr ändern → schon beim Anlegen den eigenen Key wählen. Ob Aus- und Wiedereinschalten der Verwaltung mit anderem Key hilft, ist hier nicht geprüft. Sicherer Weg unter Zeitdruck: DB neu anlegen.
- Storage mit `aws/rds` verschlüsselt, obwohl das Secret den eigenen Key hat → das sind zwei getrennte Key-Felder → beide setzen.
- `SecretStatus: impaired` → RDS kommt nicht mehr an das Secret oder den Key (z. B. Key Policy geändert, Key deaktiviert) → Ursache beheben. Der Status bleibt laut AWS bis zur nächsten Rotation `impaired`.
- Rotation sofort per `modify-db-instance` scheitert → `--apply-immediately` fehlt.
- App liest das Secret nicht → Rolle braucht `secretsmanager:GetSecretValue` auf die Secret-ARN und `kms:Decrypt` auf den Key, in privaten Subnetzen ohne NAT zusätzlich einen VPC Endpoint `secretsmanager`.

## Aufräumen

Laut AWS löscht RDS das verwaltete Secret mit, wenn die DB gelöscht wird.

```bash
aws rds delete-db-instance --db-instance-identifier bestellungen-db --skip-final-snapshot
aws rds wait db-instance-deleted --db-instance-identifier bestellungen-db
# Danach pruefen, ob das Secret weg ist
aws secretsmanager list-secrets --query "SecretList[?starts_with(Name, 'rds!db')].Name"
```

Danach Subnet Group, Security Group und zuletzt den KMS-Key (zur Löschung vormerken).

## Passende Policys

- [../../Policy/secrets-ssm-kms/secret-lesen.md](../../Policy/secrets-ssm-kms/secret-lesen.md)
- [../../Policy/secrets-ssm-kms/kms-key-nutzen.md](../../Policy/secrets-ssm-kms/kms-key-nutzen.md)
- [../../Policy/rds/rds-iam-auth.md](../../Policy/rds/rds-iam-auth.md)
- [../../Policy/lambda/python-secret-lesen.md](../../Policy/lambda/python-secret-lesen.md)
- [../../Policy/vpc/interface-endpoint-policy.md](../../Policy/vpc/interface-endpoint-policy.md)
