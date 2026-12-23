[Startseite](../../README.md) · [SSM Parameter Store](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Parameter als String und SecureString anlegen und lesen

**Dienst:** SSM Parameter Store · **Stichwörter:** parameter store, ssm parameter, put-parameter, get-parameter, securestring, string, stringlist, with-decryption, aws/ssm, kms key-id, konfiguration speichern, systems manager

## Ziel

Konfigurationswerte im Parameter Store ablegen: normale Werte als `String`, geheime Werte als `SecureString` mit eigenem KMS-Key. Danach von einer Rolle aus lesen.

## Voraussetzungen

Für `SecureString` mit eigenem Key: [../kms/eigenen-key-mit-alias-und-rotation.md](../kms/eigenen-key-mit-alias-und-rotation.md). Parameter gelten nur in der Region, in der sie angelegt wurden (`eu-central-1`).

## Schritte in der Konsole

1. Systems Manager öffnen, links **Parameter Store**, dann **Create parameter**.
2. **Name**: mit Pfad, z. B. `/firma/reports/bucket`.
3. **Parameter tier**: **Standard** (Advanced kostet und braucht es nur, wenn verlangt).
4. **Type**:
   - **String** für normale Werte. **Data type** auf `text` lassen.
   - **SecureString** für geheime Werte. Dann erscheint **KMS Key ID**. Ohne Eingabe nimmt AWS den AWS managed key `alias/aws/ssm`. Für den eigenen Key den Key wählen oder `alias/report-key` eintragen (mit `alias/` davor).
5. **Value** eintragen.
6. **Create parameter**.
7. Parameter in der Liste anklicken, Reiter **Overview** prüfen. Bei SecureString ist der Wert verdeckt, **Show** zeigt ihn.

## Schritte mit der CLI

```bash
# 1. String
aws ssm put-parameter \
  --name /firma/reports/bucket \
  --type String \
  --value firma-reports \
  --description "Name des Report-Buckets"

# 2. SecureString mit eigenem Key. Wert verdeckt einlesen.
read -s -p "Wert: " WERT; echo
aws ssm put-parameter \
  --name /firma/reports/api-key \
  --type SecureString \
  --key-id alias/report-key \
  --value "$WERT"
unset WERT

# 3. StringList (Werte mit Komma getrennt)
aws ssm put-parameter --name /firma/reports/empfaenger --type StringList --value "buchhaltung,leitung"

# 4. Lesen
aws ssm get-parameter --name /firma/reports/bucket --query Parameter.Value --output text
aws ssm get-parameter --name /firma/reports/api-key --with-decryption --query Parameter.Value --output text

# 5. Wert aendern: ohne --overwrite scheitert put-parameter bei einem bestehenden Namen
aws ssm put-parameter --name /firma/reports/bucket --type String --value firma-reports-neu --overwrite
```

Ohne `--key-id` nimmt ein SecureString den Standardkey des Kontos (`alias/aws/ssm`).

## Prüfen, ob es geht

```bash
aws ssm get-parameter --name /firma/reports/api-key \
  --query 'Parameter.[Name,Type,Version]'
# erwartet: "/firma/reports/api-key", "SecureString", 1
# ohne --with-decryption ist Value verschluesselt (unlesbar)

aws ssm describe-parameters \
  --parameter-filters Key=Name,Values=/firma/reports/api-key \
  --query 'Parameters[].[Name,Type,KeyId]'
# erwartet: KeyId = alias/report-key bzw. dein Key, nicht alias/aws/ssm
```

Von der Instanz mit Rolle: `aws ssm get-parameter --name /firma/reports/api-key --with-decryption --region eu-central-1` liefert den Klartext.

## Typische Fehler

- Wert sieht aus wie Zeichensalat → `--with-decryption` fehlt beim Lesen.
- `AccessDenied` beim Lesen eines SecureString mit eigenem Key → die Rolle braucht neben `ssm:GetParameter` auch `kms:Decrypt` auf die Key-ARN.
- Policy mit `parameter//firma/...` greift nicht → in der ARN fällt der führende Schrägstrich weg: `arn:aws:ssm:eu-central-1:111122223333:parameter/firma/reports/api-key`.
- `put-parameter` scheitert, weil der Parameter schon existiert → `--overwrite` anhängen.
- Name mit Leerzeichen oder beginnend mit `aws` oder `ssm` → laut CLI-Hilfe nicht erlaubt.
- Typ nachträglich ändern geht in der Konsole nicht → per CLI mit `--type` und `--overwrite` neu schreiben.
- Instanz in privatem Subnet ohne NAT kommt nicht zu Parameter Store → VPC Endpoint `ssm` fehlt.

## Aufräumen

```bash
aws ssm delete-parameters --names /firma/reports/bucket /firma/reports/api-key /firma/reports/empfaenger
```

Laut AWS nach dem Löschen mindestens 30 Sekunden warten, bevor ein Parameter mit demselben Namen neu angelegt wird. Erst die Parameter löschen, dann den KMS-Key zur Löschung vormerken.

## Passende Policys

- [../../Policy/secrets-ssm-kms/ssm-parameter-lesen.md](../../Policy/secrets-ssm-kms/ssm-parameter-lesen.md)
- [../../Policy/secrets-ssm-kms/kms-key-nutzen.md](../../Policy/secrets-ssm-kms/kms-key-nutzen.md)
- [../../Policy/ec2/ec2-ssm-session-manager.md](../../Policy/ec2/ec2-ssm-session-manager.md)
- [../../Policy/vpc/interface-endpoint-policy.md](../../Policy/vpc/interface-endpoint-policy.md)
