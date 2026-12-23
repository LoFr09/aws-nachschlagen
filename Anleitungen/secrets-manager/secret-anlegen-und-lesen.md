[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Secret in Secrets Manager anlegen und lesen

**Dienst:** Secrets Manager · **Stichwörter:** secrets manager, secret, geheimnis, create-secret, get-secret-value, secretstring, kms key, aws/secretsmanager, passwort speichern, api key, key/value, other type of secret

## Ziel

Ein Geheimnis (z. B. API-Schlüssel oder Zugangsdaten) verschlüsselt in Secrets Manager ablegen, mit dem eigenen KMS-Key, und es von einer Rolle aus lesen lassen.

## Voraussetzungen

Wenn ein eigener Key gefordert ist: [../kms/eigenen-key-mit-alias-und-rotation.md](../kms/eigenen-key-mit-alias-und-rotation.md). Für Datenbank-Masterpasswörter von RDS besser RDS selbst das Secret verwalten lassen: [rds-masterpasswort-von-secrets-manager-verwalten.md](rds-masterpasswort-von-secrets-manager-verwalten.md).

## Schritte in der Konsole

1. Secrets Manager öffnen, **Store a new secret**.
2. **Secret type**: **Other type of secret** (für API-Schlüssel und alles, was keine DB ist).
3. Unter **Key/value pairs** die Schlüssel und Werte eintragen, z. B. `api_user` und `api_key`.
4. **Encryption key**: aktiv den eigenen Key wählen (z. B. `report-key`), nicht `aws/secretsmanager` stehen lassen, wenn ein eigener Key verlangt ist. **Next**.
5. **Secret name**: z. B. `firma/reports/api`. Optional Beschreibung und Tags. **Next**.
6. Rotation hier aus lassen (für Nicht-DB-Secrets braucht es eine eigene Lambda). **Next**.
7. **Store**. Taucht das Secret nicht auf, die Liste neu laden.

## Schritte mit der CLI

Werte nicht direkt in den Befehl tippen, sonst stehen sie in der Shell-History. Besser aus einer Datei lesen und die Datei danach löschen.

```bash
# 1. Inhalt in eine Datei (Werte verdeckt einlesen)
read -s -p "API-Key: " APIKEY; echo
printf '{"api_user":"report-dienst","api_key":"%s"}' "$APIKEY" > secret.json
unset APIKEY

# 2. Secret anlegen, mit eigenem Key. ARN merken.
SECRET_ARN=$(aws secretsmanager create-secret \
  --name firma/reports/api \
  --description "API-Zugang fuer den Report-Dienst" \
  --kms-key-id alias/report-key \
  --secret-string file://secret.json \
  --tags Key=Projekt,Value=reports \
  --query ARN --output text)
rm -f secret.json
echo "$SECRET_ARN"   # arn:aws:secretsmanager:eu-central-1:111122223333:secret:firma/reports/api-AbCdEf

# 3. Wert spaeter aendern (neue Version)
# aws secretsmanager put-secret-value --secret-id firma/reports/api --secret-string file://secret.json

# 4. Lesen (nur zum Testen, nicht in Logs kopieren)
aws secretsmanager get-secret-value --secret-id firma/reports/api --query SecretString --output text
```

Ohne `--kms-key-id` verschlüsselt Secrets Manager mit dem AWS managed key `aws/secretsmanager`.

Die ARN eines Secrets endet mit einem Bindestrich und sechs zufälligen Zeichen. In einer IAM-Policy deshalb `...:secret:firma/reports/api-*` schreiben oder die volle ARN aus `describe-secret` nehmen.

## Prüfen, ob es geht

```bash
aws secretsmanager describe-secret --secret-id firma/reports/api \
  --query '[Name,KmsKeyId,ARN]'
# erwartet: Name, die ARN oder ID deines eigenen Keys (nicht leer), volle Secret-ARN
```

Von der Instanz oder Lambda mit der Rolle:

```bash
aws secretsmanager get-secret-value --secret-id "$SECRET_ARN" --region eu-central-1
# erwartet: JSON mit SecretString

aws secretsmanager list-secrets --region eu-central-1
# erwartet bei Least Privilege: AccessDenied (die Rolle darf nur das eine Secret lesen)
```

## Typische Fehler

- `AccessDenied` bei `get-secret-value`, obwohl `secretsmanager:GetSecretValue` erlaubt ist → bei eigenem Key fehlt `kms:Decrypt` auf den Key → in der IAM-Policy oder Key Policy ergänzen ([../kms/key-policy-anpassen.md](../kms/key-policy-anpassen.md)).
- Policy mit `...:secret:firma/reports/api` ohne Endung greift nicht → die ARN hat sechs Zufallszeichen am Ende → `-*` anhängen oder volle ARN.
- Instanz in privatem Subnet ohne NAT kommt nicht zu Secrets Manager → Interface VPC Endpoint `secretsmanager` mit privatem DNS fehlt.
- Secret ist mit `aws/secretsmanager` verschlüsselt statt mit eigenem Key → beim Anlegen Standard stehen gelassen → mit `aws secretsmanager update-secret --secret-id firma/reports/api --kms-key-id alias/report-key` umstellen.
- Neues Secret mit gleichem Namen geht nicht → das alte ist noch in der Wiederherstellungsfrist → `restore-secret` oder sofort endgültig löschen (siehe unten).

## Aufräumen

Secrets werden standardmässig erst nach einer Frist (7 bis 30 Tage, Standard 30) endgültig gelöscht.

```bash
# Mit kuerzester Frist
aws secretsmanager delete-secret --secret-id firma/reports/api --recovery-window-in-days 7
# Oder sofort, ohne Wiederherstellung (nur wenn sicher)
aws secretsmanager delete-secret --secret-id firma/reports/api --force-delete-without-recovery
```

Erst das Secret löschen, dann den KMS-Key zur Löschung vormerken.

## Passende Policys

- [../../Policy/secrets-ssm-kms/secret-lesen.md](../../Policy/secrets-ssm-kms/secret-lesen.md)
- [../../Policy/secrets-ssm-kms/kms-key-nutzen.md](../../Policy/secrets-ssm-kms/kms-key-nutzen.md)
- [../../Policy/lambda/lambda-secrets.md](../../Policy/lambda/lambda-secrets.md)
- [../../Policy/lambda/python-secret-lesen.md](../../Policy/lambda/python-secret-lesen.md)
- [../../Policy/ecs/ecs-execution-role-secrets.md](../../Policy/ecs/ecs-execution-role-secrets.md)
- [../../Policy/vpc/interface-endpoint-policy.md](../../Policy/vpc/interface-endpoint-policy.md)
