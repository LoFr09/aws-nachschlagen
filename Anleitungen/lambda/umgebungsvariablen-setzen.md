[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Umgebungsvariablen einer Lambda-Funktion setzen

**Dienst:** Lambda · **Stichwörter:** lambda, umgebungsvariablen, environment variables, env, os.environ, konfiguration, tabellenname, bucketname, update function configuration, variables

## Ziel
Eine Umgebungsvariable ist ein Wert neben dem Code, zum Beispiel ein Bucket-Name. Du änderst ihn, ohne den Code anzufassen.

## Voraussetzungen
[Funktion `report-schreiber`](funktion-mit-eigener-rolle-erstellen.md). Passwörter gehören nicht hierher, sondern in den [Secrets Manager](../secrets-manager/secret-anlegen-und-lesen.md).

## Schritte in der Konsole
1. Lambda → `report-schreiber` → **Configuration** → **Environment variables**.
2. **Edit** → **Add environment variable**.
3. Key `BUCKET_NAME`, Value `firma-reports`.
4. **Save**.
5. Tab **Code** → Wert im Code lesen → **Deploy**:

```python
import os

BUCKET = os.environ["BUCKET_NAME"]


def lambda_handler(event, context):
    return {"bucket": BUCKET}
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Name der Tabelle | Key `TABELLE`, Value `Bestellungen` |
| Standardwert, wenn sie fehlt | `os.environ.get("TABELLE", "Bestellungen")` |
| Zahl | im Code `int(os.environ["ANZAHL"])` |
| Passwort oder Schlüssel | [Secret im Code lesen](../../Policy/lambda/python-secret-lesen.md) |

## Prüfen
Tab **Test** → **Test**. Die Antwort zeigt `firma-reports`.

## Typische Fehler
- `KeyError: 'BUCKET_NAME'` → Name im Code und in der Konsole vergleichen. Gross und klein zählt.
- Alter Wert → der Wert steht noch fest im Code.
- Leerzeichen am Ende des Werts → Wert neu eintippen.

## Aufräumen
**Environment variables** → **Edit** → Zeile entfernen → **Save**.

## Mehr dazu
[Lambda einfach erklärt](einfach-erklaert.md) · [Policy: Secret lesen](../../Policy/lambda/lambda-secrets.md) · [Policy: Parameter lesen](../../Policy/secrets-ssm-kms/ssm-parameter-lesen.md) · [AWS: Umgebungsvariablen](https://docs.aws.amazon.com/lambda/latest/dg/configuration-envvars.html)
