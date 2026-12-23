[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Zugriffsschlüssel (Access Key) wechseln

**Dienst:** IAM · **Stichwörter:** access key, zugriffsschlüssel, rotieren, rotation, wechseln, deaktivieren, LimitExceeded, last used, schlüssel geleakt, create-access-key, update-access-key, delete-access-key

## Ziel
Den Access Key von `app-benutzer` ohne Unterbruch ersetzen: neuen anlegen, umstellen, alten deaktivieren, dann löschen.

## Voraussetzungen
- CLI-Profil `app` benutzt den alten Schlüssel. Dein Admin-Profil ist `default`.
- Ein Benutzer kann höchstens **zwei** Schlüssel haben.
- Schlüssel ist geleakt? Zuerst den alten deaktivieren (Schritt 4), dann den neuen anlegen.
- Auf EC2 und in Lambda keine Schlüssel benutzen, sondern eine [Rolle](rolle-fuer-ec2-mit-instance-profile.md).

## Schritte in der Konsole
1. IAM → **Users** → `app-benutzer` → **Security credentials**.
2. **Access keys** → **Create access key** → **Other** → **Next** → **Create access key**.
3. Secret sicher ablegen. Es wird nur jetzt angezeigt → **Done**.
4. Anwendung auf den neuen Schlüssel umstellen und testen.
5. Alter Schlüssel: **Last used** ansehen → **Actions** → **Deactivate** → bestätigen.
6. Läuft alles weiter: **Actions** → **Delete** → bestätigen.

## Schritte mit der CLI
```bash
BENUTZER=app-benutzer

# 1. Vorhandene Schlüssel
aws iam list-access-keys --user-name $BENUTZER \
  --query 'AccessKeyMetadata[].[AccessKeyId,Status,CreateDate]' --output table
ALT_ID=$(aws iam list-access-keys --user-name $BENUTZER \
  --query 'AccessKeyMetadata[0].AccessKeyId' --output text)

# 2. Neuen anlegen und direkt ins Profil "app" schreiben, ohne ihn anzuzeigen
read NEU_ID NEU_SECRET < <(aws iam create-access-key --user-name $BENUTZER \
  --query 'AccessKey.[AccessKeyId,SecretAccessKey]' --output text)
aws configure set aws_access_key_id "$NEU_ID" --profile app
aws configure set aws_secret_access_key "$NEU_SECRET" --profile app
unset NEU_SECRET

# 3. Neuen testen
sleep 10
aws sts get-caller-identity --profile app --query Arn --output text

# 4. Wird der alte noch benutzt? Dann deaktivieren
aws iam get-access-key-last-used --access-key-id $ALT_ID --query AccessKeyLastUsed
aws iam update-access-key --user-name $BENUTZER --access-key-id $ALT_ID --status Inactive

# 5. Erst wenn alles weiterläuft: alten löschen
aws iam delete-access-key --user-name $BENUTZER --access-key-id $ALT_ID
```
Geht nach Schritt 4 etwas nicht mehr: gleicher Befehl mit `--status Active`.

## Prüfen, ob es geht
```bash
aws iam list-access-keys --user-name $BENUTZER \
  --query 'AccessKeyMetadata[].[AccessKeyId,Status]' --output text
```
Erwartet: nur noch der neue Schlüssel, `Active`. Schritt 3 zeigt `user/app-benutzer`.

## Typische Fehler
- `LimitExceeded` → es gibt schon zwei Schlüssel → den unbenutzten zuerst löschen.
- `InvalidClientTokenId` gleich nach dem Anlegen → ein paar Sekunden warten.
- Falscher Schlüssel als «alt» → bei zwei Schlüsseln `ALT_ID` von Hand aus der Tabelle setzen.
- Schlüssel im Git-Repo → aus der Datei löschen reicht nicht → sofort deaktivieren und ersetzen.

## Aufräumen
```bash
unset ALT_ID NEU_ID
```
Schlüssel gar nicht mehr nötig: auch den neuen mit `delete-access-key` löschen.

## Mehr dazu
- [AWS: Access Keys erneuern](https://docs.aws.amazon.com/IAM/latest/UserGuide/id-credentials-access-keys-update.html)
- [Credential Report und letzte Nutzung](credential-report-und-letzte-nutzung.md)
- [Policy: eigene Schlüssel verwalten](../../Policy/iam/iam-eigene-zugriffsschluessel.md)
