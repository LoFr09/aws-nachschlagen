[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Umgebungsvariablen einer Lambda-Funktion setzen

**Dienst:** Lambda · **Stichwörter:** lambda, umgebungsvariablen, environment variables, env, os.environ, konfiguration, tabellenname, bucketname, update function configuration, variables

## Ziel
Werte wie Bucket- oder Tabellenname nicht in den Code schreiben, sondern als Umgebungsvariable setzen und im Code lesen.

## Voraussetzungen
Funktion existiert: [Funktion mit eigener Rolle erstellen](funktion-mit-eigener-rolle-erstellen.md).

Keine Passwörter oder Schlüssel als Umgebungsvariable. Dafür Secrets Manager benutzen (siehe «Passende Policys»).

## Schritte in der Konsole
1. Lambda → `report-schreiber` → Tab **Configuration** → **Environment variables**.
2. **Edit** → **Add environment variable**.
3. Key `BUCKET_NAME`, Value `firma-reports`. Weitere: Key `TABELLE`, Value `Bestellungen`.
4. **Save**.

## Schritte mit der CLI
```bash
FUNKTION=report-schreiber

# ACHTUNG: Dieser Befehl ersetzt ALLE Variablen. Immer alle mitgeben, die bleiben sollen.
aws lambda update-function-configuration \
  --function-name $FUNKTION \
  --environment "Variables={BUCKET_NAME=firma-reports,TABELLE=Bestellungen}"
aws lambda wait function-updated-v2 --function-name $FUNKTION
```

Beim Erstellen geht es gleich: `aws lambda create-function ... --environment "Variables={BUCKET_NAME=firma-reports}"`.

So liest der Code die Werte:
```python
import os

BUCKET = os.environ["BUCKET_NAME"]
TABELLE = os.environ.get("TABELLE", "Bestellungen")


def lambda_handler(event, context):
    print("Schreibe nach", BUCKET, "und", TABELLE)
    return {"bucket": BUCKET, "tabelle": TABELLE}
```
`os.environ["X"]` bricht ab, wenn die Variable fehlt. `os.environ.get("X", "Standard")` nimmt dann den Standardwert.

## Prüfen, ob es geht
```bash
aws lambda get-function-configuration \
  --function-name report-schreiber \
  --query Environment.Variables
```
Erwartet:
```
{
    "BUCKET_NAME": "firma-reports",
    "TABELLE": "Bestellungen"
}
```
Dann einmal aufrufen ([Test-Event und Logs prüfen](test-event-und-logs-pruefen.md)), die Ausgabe zeigt die Werte.

## Typische Fehler
- Eine alte Variable ist nach dem Update weg → `update-function-configuration --environment` ersetzt alle Variablen → alle Variablen zusammen setzen.
- `KeyError: 'BUCKET_NAME'` im Log → Name im Code und in der Konfiguration unterschiedlich geschrieben (Gross-/Kleinschreibung zählt).
- Variable gesetzt, Funktion liest trotzdem den alten Wert → Code liest den Wert nicht aus `os.environ`, sondern hat ihn fest eingetragen.

## Aufräumen
Variablen leeren: `aws lambda update-function-configuration --function-name report-schreiber --environment "Variables={}"`.

## Passende Policys
- [Lambda liest Secret](../../Policy/lambda/lambda-secrets.md)
- [Python: Secret lesen](../../Policy/lambda/python-secret-lesen.md)
- [SSM-Parameter lesen](../../Policy/secrets-ssm-kms/ssm-parameter-lesen.md)
