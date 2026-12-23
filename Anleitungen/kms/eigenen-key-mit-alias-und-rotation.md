[Startseite](../../README.md) · [KMS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Eigenen KMS-Key mit Alias und automatischer Rotation anlegen

**Dienst:** KMS · **Stichwörter:** kms, customer managed key, kundenverwalteter schlüssel, cmk, create-key, alias, create-alias, key rotation, schlüsselrotation, enable-key-rotation, symmetric, schedule-key-deletion

## Ziel

Einen eigenen symmetrischen KMS-Key (customer managed key) mit Alias anlegen, die automatische Rotation einschalten und den Key danach in anderen Diensten auswählen.

## Voraussetzungen

Keine. Wenn klar ist, welche Rollen den Key benutzen sollen, diese vorher anlegen. Dann kannst du sie im Assistenten direkt als Key users eintragen ([../iam/rolle-fuer-ec2-mit-instance-profile.md](../iam/rolle-fuer-ec2-mit-instance-profile.md)).

## Schritte in der Konsole

1. KMS öffnen, Region oben rechts prüfen (`eu-central-1`).
2. Links **Customer managed keys**, dann **Create key**.
3. **Key type**: **Symmetric**. **Key usage**: **Encrypt and decrypt**. **Next**.
4. **Alias**: nur den Namen eintragen, z. B. `report-key`. **Nicht** `alias/` davor schreiben, das setzt die Konsole selbst. Sonst heisst der Alias `alias/alias/report-key`.
5. Optional Beschreibung und Tags. **Next**.
6. **Key administrators**: die Admin-Rolle oder den eigenen Benutzer wählen. **Next**.
7. **Key users**: die Rollen wählen, die mit dem Key ver- und entschlüsseln sollen. **Next**.
8. Key Policy kontrollieren, **Next**, **Finish**.
9. Rotation: den Key öffnen, Reiter **Key rotation**, im Abschnitt **Automatic key rotation** **Edit**, **Key rotation** auf **Enable**. Optional Rotationsperiode (90 bis 2560 Tage, Standard 365). **Save**.

## Schritte mit der CLI

```bash
# 1. Key anlegen, Key-ID merken
KEY_ID=$(aws kms create-key \
  --description "Key fuer firma-reports" \
  --tags TagKey=Projekt,TagValue=reports \
  --query KeyMetadata.KeyId --output text)
echo "$KEY_ID"

# 2. Alias anlegen. Hier MUSS alias/ davor stehen.
aws kms create-alias --alias-name alias/report-key --target-key-id "$KEY_ID"

# 3. Automatische Rotation einschalten (ohne Periode: 365 Tage)
aws kms enable-key-rotation --key-id "$KEY_ID"
# oder mit eigener Periode (90 bis 2560 Tage):
# aws kms enable-key-rotation --key-id "$KEY_ID" --rotation-period-in-days 180

# 4. Key-ARN fuer Policys holen
KEY_ARN=$(aws kms describe-key --key-id alias/report-key --query KeyMetadata.Arn --output text)
echo "$KEY_ARN"   # arn:aws:kms:eu-central-1:111122223333:key/...
```

Achtung: `create-key` per CLI setzt eine andere Standard-Key-Policy als die Konsole. Sie enthält nur die Freigabe für das Konto (Root), keine Key administrators und keine Key users. Wer den Key benutzen darf, regelst du dann über IAM-Policys oder du passt die Key Policy an: [key-policy-anpassen.md](key-policy-anpassen.md).

Den Key in anderen Diensten benutzen: Bei S3, EBS, RDS, Secrets Manager oder Parameter Store **aktiv den eigenen Key wählen**. Vorausgewählt ist dort meist der AWS managed key (`aws/s3`, `aws/rds`, `aws/secretsmanager`, `aws/ssm`).

## Prüfen, ob es geht

```bash
aws kms describe-key --key-id alias/report-key \
  --query 'KeyMetadata.[KeyState,KeyManager,KeySpec]'
# erwartet: "Enabled", "CUSTOMER", "SYMMETRIC_DEFAULT"

aws kms list-aliases --key-id "$KEY_ID" --query 'Aliases[].AliasName'
# erwartet: [ "alias/report-key" ]   (nicht alias/alias/...)

aws kms get-key-rotation-status --key-id "$KEY_ID"
# erwartet: "KeyRotationEnabled": true, "RotationPeriodInDays": 365
```

## Typische Fehler

- Alias heisst `alias/alias/report-key` → in der Konsole `alias/` selbst eingetippt → Alias löschen (`delete-alias`) und ohne Präfix neu anlegen.
- Alias wird abgelehnt → Name beginnt mit `alias/aws/`, das ist für AWS managed keys reserviert.
- Dienst ist mit `aws/rds` oder `aws/s3` verschlüsselt statt mit dem eigenen Key → Standardwert nicht geändert → beim Anlegen aktiv den eigenen Key wählen. Bei RDS hat `modify-db-instance` keine Option für den Storage-Key, die DB muss mit dem richtigen Key neu angelegt werden.
- `enable-key-rotation` mit Alias als `--key-id` scheitert → laut CLI-Hilfe braucht der Befehl Key-ID oder Key-ARN → `$KEY_ID` verwenden.
- Rolle darf `s3:GetObject`, Lesen scheitert trotzdem → `kms:Decrypt` auf die Key-ARN fehlt. Ein Alias geht als Resource nicht.
- Reiter **Key rotation** fehlt → Key ist nicht symmetrisch oder hat importiertes Key-Material, dort gibt es keine automatische Rotation.

## Aufräumen

KMS löscht nicht sofort. Ein Key wird zur Löschung vorgemerkt, die Wartezeit ist 7 bis 30 Tage (Standard 30). In der Zeit kannst du die Löschung abbrechen.

```bash
# 1. Alias loeschen (sonst bleibt der Name belegt)
aws kms delete-alias --alias-name alias/report-key
# 2. Key zur Loeschung vormerken, kuerzeste Frist
aws kms schedule-key-deletion --key-id "$KEY_ID" --pending-window-in-days 7
# Falls doch noch gebraucht:
# aws kms cancel-key-deletion --key-id "$KEY_ID"
```

Vorher alles löschen, was mit dem Key verschlüsselt ist und noch gebraucht wird. Nach der Löschung des Keys ist es nicht mehr lesbar.

## Passende Policys

- [../../Policy/secrets-ssm-kms/kms-key-nutzen.md](../../Policy/secrets-ssm-kms/kms-key-nutzen.md)
- [../../Policy/secrets-ssm-kms/kms-key-policy-standard.md](../../Policy/secrets-ssm-kms/kms-key-policy-standard.md)
- [../../Policy/secrets-ssm-kms/kms-key-policy-dienst.md](../../Policy/secrets-ssm-kms/kms-key-policy-dienst.md)
- [../../Policy/s3/s3-nur-verschluesselt-hochladen.md](../../Policy/s3/s3-nur-verschluesselt-hochladen.md)
