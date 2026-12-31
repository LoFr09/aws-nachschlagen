[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Werte ausserhalb vom Code speichern (Umgebungsvariablen)

## Ziel
Eine Umgebungsvariable ist ein Wert neben dem Code, zum Beispiel ein Bucket-Name. Du änderst ihn, ohne den Code anzufassen.

**Wieso?** Der Laden gibt heute 15 % Rabatt, morgen 20 %. Du änderst nur die Zahl in den Einstellungen, der Code bleibt gleich.

## Welche Variablen braucht der Code?
Im Code nach `os.environ` suchen (Ctrl+F). Der **Name** steht im Code, der **Wert** in der Aufgabe:

| Im Code | In der Aufgabe | Key | Value |
|---|---|---|---|
| `os.environ["DISCOUNT_FROM_DAYS"]` | «for 7 days or more» | `DISCOUNT_FROM_DAYS` | `7` |
| `os.environ["DISCOUNT_PERCENT"]` | «a discount of 15%» | `DISCOUNT_PERCENT` | `15` |
| `os.environ["TABLE_NAME"]` | «table `orders`» | `TABLE_NAME` | `orders` |

Ohne Anführungszeichen, bei Zahlen ohne `%`.

## Voraussetzungen
[Funktion `report-schreiber`](funktion-erstellen-mit-rolle.md). Passwörter gehören nicht hierher, sondern in den [Secrets Manager](../secrets-manager/passwort-speichern-und-lesen-secret.md).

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
| Passwort oder Schlüssel | [Secret im Code lesen](../../Policy/lambda/code-passwort-lesen-secret.md) |

## Prüfen
Tab **Test** → **Test**. Die Antwort zeigt `firma-reports`.

## Typische Fehler
- `KeyError: 'BUCKET_NAME'` → Name im Code und in der Konsole vergleichen. Gross und klein zählt.
- Alter Wert → der Wert steht noch fest im Code.
- Leerzeichen am Ende des Werts → Wert neu eintippen.

## Aufräumen
**Environment variables** → **Edit** → Zeile entfernen → **Save**.

## Mehr dazu
[Lambda einfach erklärt](einfach-erklaert.md) · [Policy: Secret lesen](../../Policy/lambda/funktion-darf-passwort-lesen-secret.md) · [Policy: Parameter lesen](../../Policy/secrets-ssm-kms/darf-gespeicherte-werte-lesen-parameter-store.md) · [AWS: Umgebungsvariablen](https://docs.aws.amazon.com/lambda/latest/dg/configuration-envvars.html)

---

**Dienst:** Lambda · **Stichwörter:** lambda, umgebungsvariablen, environment variables, env, os.environ, konfiguration, tabellenname, bucketname, update function configuration, variables, Lambda-Funktion
