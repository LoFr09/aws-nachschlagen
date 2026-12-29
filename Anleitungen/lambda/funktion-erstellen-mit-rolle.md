[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Funktion erstellen (mit Rolle)

## Ziel
Eine Funktion ist Code, der ohne eigenen Server läuft. Ihre Rolle bestimmt, was sie in AWS darf.

## Schritte in der Konsole
Zuerst die Rolle:
1. IAM → **Roles** → **Create role**.
2. **AWS service** → Use case **Lambda** → **Next**.
3. `AWSLambdaBasicExecutionRole` anhaken (Logs schreiben).
4. Weitere Policys (Rechtelisten) anhaken → **Next**.
5. Name `report-schreiber-rolle` → **Create role**.

Dann die Funktion:

6. Lambda → **Create function** (neu auch **Create Event Function**) → **Author from scratch**.
7. Name `report-schreiber`, Runtime (Programmiersprache) **Python 3.12**, Architecture **x86_64**.
8. **Change default execution role** → **Use an existing role** → `report-schreiber-rolle`.
9. **Create function**.
10. Tab **Code** → Code einfügen → **Deploy**.

```python
def lambda_handler(event, context):
    print("Event:", event)
    return {"statusCode": 200, "body": "ok"}
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Datei aus S3 lesen | Rolle: [Policy S3 lesen](../../Policy/lambda/funktion-darf-dateien-aus-s3-lesen.md) |
| Nach S3 schreiben | Rolle: [Policy S3 schreiben](../../Policy/lambda/funktion-darf-dateien-in-s3-speichern.md) |
| Tabelle benutzen | Rolle: [Policy DynamoDB](../../Policy/lambda/funktion-darf-tabelle-lesen-und-schreiben.md) |
| Code als Zip gegeben | Tab **Code** → **Upload from** → **.zip file** |
| Handler (Startpunkt im Code) | **Runtime settings** → **Edit**, Form `datei.funktion` |

## Prüfen
1. Tab **Test** → **Test**: `"statusCode": 200`.
2. **Configuration** → **Permissions** zeigt `report-schreiber-rolle`.

## Typische Fehler
- `AccessDeniedException` → Recht an genau diese Rolle hängen.
- `Unable to import module` → Datei liegt im Zip in einem Unterordner.
- `Handler 'lambda_handler' missing` → Name im Code und im Handler vergleichen.
- Alte Ausgabe → **Deploy** klicken.

## Aufräumen
Funktion löschen, dann Rolle, dann Log Group `/aws/lambda/report-schreiber` in CloudWatch.

## Mehr dazu
[Lambda einfach erklärt](einfach-erklaert.md) · [Testen und Logs](funktion-testen-und-fehler-lesen.md) · [Trust Policy für Lambda](../../Policy/rollen/rolle-fuer-lambda.md) · [AWS: Erste Funktion](https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html)

---

**Dienst:** Lambda · **Stichwörter:** lambda, funktion erstellen, create function, python, execution role, ausführungsrolle, trust policy, zip, deployment, handler, lambda_function, AWSLambdaBasicExecutionRole, Lambda-Funktion
