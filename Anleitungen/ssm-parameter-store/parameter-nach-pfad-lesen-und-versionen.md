[Startseite](../../README.md) · [SSM Parameter Store](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Parameter nach Pfad lesen, Versionen und Verlauf ansehen

**Dienst:** SSM Parameter Store · **Stichwörter:** parameter hierarchie, pfad, path, get-parameters-by-path, recursive, get-parameters, get-parameter-history, version, label, label-parameter-version, getparametersbypath accessdenied

## Ziel

Viele Parameter unter einem gemeinsamen Pfad auf einmal lesen (z. B. alle Einstellungen einer App), ältere Versionen ansehen und eine Version mit einem Label versehen.

## Voraussetzungen

Parameter mit gemeinsamem Pfad existieren, z. B. `/firma/reports/bucket` und `/firma/reports/api-key`: [string-und-securestring-anlegen-und-lesen.md](string-und-securestring-anlegen-und-lesen.md).

## Schritte in der Konsole

1. Systems Manager → **Parameter Store**.
2. In der Suche den Pfad eingeben, z. B. `/firma/reports`, um alle Parameter darunter zu sehen.
3. Parameter anklicken. Die früheren Werte stehen im Verlauf des Parameters (Reiter für die History).

## Schritte mit der CLI

```bash
# 1. Alle Parameter direkt unter dem Pfad, SecureStrings entschluesselt
aws ssm get-parameters-by-path \
  --path /firma/reports \
  --with-decryption \
  --query 'Parameters[].[Name,Value]' --output table

# 2. Auch Unterebenen (z. B. /firma/reports/db/host)
aws ssm get-parameters-by-path --path /firma/reports --recursive --with-decryption

# 3. Mehrere Parameter mit Namen
aws ssm get-parameters --names /firma/reports/bucket /firma/reports/api-key --with-decryption \
  --query 'Parameters[].[Name,Value]'

# 4. Verlauf (alle Versionen) eines Parameters
aws ssm get-parameter-history --name /firma/reports/bucket \
  --query 'Parameters[].[Version,Value,LastModifiedDate]' --output table

# 5. Bestimmte Version lesen (Name:Version)
aws ssm get-parameter --name /firma/reports/bucket:1 --query Parameter.Value --output text

# 6. Label setzen und ueber das Label lesen (Name:Label)
aws ssm label-parameter-version --name /firma/reports/bucket --parameter-version 2 --labels produktiv
aws ssm get-parameter --name /firma/reports/bucket:produktiv --query Parameter.Value --output text
```

## Prüfen, ob es geht

```bash
aws ssm get-parameters-by-path --path /firma/reports --query 'length(Parameters)'
# erwartet: Anzahl der Parameter direkt unter /firma/reports

aws ssm get-parameters --names /firma/reports/bucket /gibt/es/nicht --query InvalidParameters
# erwartet: [ "/gibt/es/nicht" ]  (fehlende Namen landen hier statt in einem Fehler)
```

## Typische Fehler

- `get-parameters-by-path` liefert Unterebenen nicht → `--recursive` fehlt.
- `AccessDenied` bei `get-parameters-by-path`, obwohl die Policy `parameter/firma/reports/*` erlaubt → laut AWS wird `GetParametersByPath` gegen den angefragten Pfad geprüft, nicht gegen die einzelnen Parameter. Den Pfad selbst (`arn:aws:ssm:eu-central-1:111122223333:parameter/firma/reports`) zusätzlich in die Resource aufnehmen. (Aus der Doku abgeleitet, nicht selbst getestet.)
- Least Privilege gilt nicht → wer `GetParametersByPath` auf `/firma` darf, bekommt laut AWS alles darunter, auch Parameter, die für andere Aktionen verboten sind → Pfadrechte so eng wie möglich.
- Ein Deny nur auf `ssm:GetParameter` sperrt nicht → jede Leseaktion wird laut AWS einzeln geprüft (`GetParameters`, `GetParametersByPath`, `GetParameterHistory`) → `ssm:GetParameter*` verwenden.
- Werte verschlüsselt → `--with-decryption` vergessen.

## Aufräumen

```bash
# Alle Namen unter dem Pfad holen und loeschen
NAMEN=$(aws ssm get-parameters-by-path --path /firma/reports --recursive --query 'Parameters[].Name' --output text)
aws ssm delete-parameters --names $NAMEN
```

`delete-parameters` nimmt laut CLI-Hilfe höchstens 10 Namen pro Aufruf. Bei mehr Parametern in Gruppen löschen.

## Passende Policys

- [../../Policy/secrets-ssm-kms/ssm-parameter-lesen.md](../../Policy/secrets-ssm-kms/ssm-parameter-lesen.md)
- [../../Policy/secrets-ssm-kms/kms-key-nutzen.md](../../Policy/secrets-ssm-kms/kms-key-nutzen.md)
- [../../Policy/grundlagen/arn-aufbau.md](../../Policy/grundlagen/arn-aufbau.md)
