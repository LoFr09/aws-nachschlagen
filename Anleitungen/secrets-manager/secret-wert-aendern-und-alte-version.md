[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Secret ändern und zur alten Version zurück

**Dienst:** Secrets Manager · **Stichwörter:** secrets manager, version, AWSCURRENT, AWSPREVIOUS, put-secret-value, update-secret-version-stage, rollback, alter wert, zurückrollen, staging label

## Ziel
Neuen Wert setzen, alten Wert ansehen und bei Bedarf zurückrollen.

## Voraussetzungen
Keine. Bei bestehendem Secret Schritt 1 weglassen und den Namen anpassen.

## Schritte in der Konsole
1. Secrets Manager → Secret öffnen → **Overview**.
2. **Retrieve secret value** → **Edit**.
3. Neuen Wert eintragen → **Save**.

Zurückrollen geht nur mit der CLI.

## Schritte mit der CLI
```bash
# 1. Secret mit erstem Wert
umask 077
aws secretsmanager get-random-password --query RandomPassword --output text | tr -d '\n' > wert.txt
aws secretsmanager create-secret --name demo/version --secret-string file://wert.txt

# 2. Neuen Wert setzen. Der alte heisst danach AWSPREVIOUS.
aws secretsmanager get-random-password --query RandomPassword --output text | tr -d '\n' > wert.txt
aws secretsmanager put-secret-value --secret-id demo/version --secret-string file://wert.txt
rm -f wert.txt

# 3. Versionen ansehen
aws secretsmanager list-secret-version-ids --secret-id demo/version \
  --query 'Versions[].[VersionId,VersionStages[0]]' --output table

# 4. Alten Wert lesen
aws secretsmanager get-secret-value --secret-id demo/version \
  --version-stage AWSPREVIOUS --query SecretString --output text

# 5. Zurückrollen: AWSCURRENT auf die alte Version schieben
NEU=$(aws secretsmanager get-secret-value --secret-id demo/version \
  --version-stage AWSCURRENT --query VersionId --output text)
ALT=$(aws secretsmanager get-secret-value --secret-id demo/version \
  --version-stage AWSPREVIOUS --query VersionId --output text)
aws secretsmanager update-secret-version-stage --secret-id demo/version \
  --version-stage AWSCURRENT --move-to-version-id "$ALT" --remove-from-version-id "$NEU"
```

## Prüfen, ob es geht
```bash
echo "$ALT"
aws secretsmanager get-secret-value --secret-id demo/version --query VersionId --output text
```
Erwartet: beide IDs sind gleich, die alte Version gilt wieder.

## Typische Fehler
- Anwendung nutzt noch den alten Wert → sie hat ihn zwischengespeichert → neu starten, bei ECS neu ausrollen.
- Datenbank-Login geht nicht mehr → das Secret ändert das Passwort in der Datenbank nicht → dort auch ändern oder [Rotation](rotation-mit-lambda-fuer-rds-secret.md) nutzen.
- `update-secret-version-stage` scheitert → `--remove-from-version-id` fehlt oder ist nicht die aktuelle Version.

## Aufräumen
```bash
aws secretsmanager delete-secret --secret-id demo/version --recovery-window-in-days 7
```

## Mehr dazu
- [AWS: Wert ändern](https://docs.aws.amazon.com/secretsmanager/latest/userguide/manage_update-secret-value.html)
- [AWS: Versionen](https://docs.aws.amazon.com/secretsmanager/latest/userguide/whats-in-a-secret.html)
- [Secret mit mehreren Werten](secret-mit-mehreren-werten-json.md)
