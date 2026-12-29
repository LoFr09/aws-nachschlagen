[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda schreibt Dateien in einen privaten S3-Bucket

**Dienst:** Lambda, IAM, S3 · **Stichwörter:** lambda, python, s3, putobject, ausführungsrolle, execution role, least privilege, reports, präfix, block public access, test event, accessdenied

## Ziel
Lambda führt deinen Code aus, ohne Server. Jeder Aufruf legt eine Datei in einem privaten Bucket (Ablage in S3) unter `reports/` ab. Die Funktion darf nur das und Logs schreiben.

## Schritte
1. **S3:** Bucket erstellen, «Gesamten öffentlichen Zugriff blockieren» eingeschaltet lassen.
2. **IAM > Richtlinien:** Policy als JSON anlegen. Text aus [Lambda: in S3 schreiben](../../Policy/lambda/lambda-s3-schreiben.md), dann `REGION`, `KONTO-ID`, `FUNKTION` und `BUCKET` ersetzen.
3. **IAM > Rollen:** AWS-Service **Lambda** wählen, diese Policy anhängen.
4. **Lambda > Funktion erstellen:** Python, vorhandene Rolle wählen. Der Name muss gleich sein wie `FUNKTION` in der Policy.
5. Code aus [Python: Datei in S3 ablegen](../../Policy/lambda/python-s3-put.md) einfügen, Bucket und Text anpassen, **Deploy**.
6. **Test** mit leerem Ereignis `{}`.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| anderer Ordner, z. B. `logs/` | in der Policy **und** im Code |
| Datei lesen statt schreiben | [Policy](../../Policy/lambda/lambda-s3-lesen.md) und [Code](../../Policy/lambda/python-s3-get.md) zum Lesen |
| in eine Tabelle schreiben | [Policy](../../Policy/lambda/lambda-dynamodb.md) und [Code](../../Policy/lambda/python-dynamodb-put.md) für DynamoDB |

## Prüfen
1. Der Test ist erfolgreich.
2. Im Bucket liegt unter `reports/` eine Datei mit deinem Text.
3. CloudWatch > Protokollgruppen > `/aws/lambda/FUNKTION` zeigt keinen Fehler.

## Typische Fehler
- `AccessDenied` → Bucket oder Ordner in der Policy ist anders als im Code.
- Alter Code läuft → **Deploy** vergessen.
- Keine Protokollgruppe → Funktionsname in der Policy falsch.
- Handler nicht gefunden → Datei `lambda_function.py`, Handler `lambda_function.lambda_handler`.

## Aufräumen
Funktion, Protokollgruppe, Rolle und Policy löschen. Bucket zuerst leeren, dann löschen. Gespeicherte Dateien kosten.

## Mehr dazu
[Lambda einfach erklärt](../lambda/einfach-erklaert.md) · [Funktion mit eigener Rolle](../lambda/funktion-mit-eigener-rolle-erstellen.md) · [Test und Logs prüfen](../lambda/test-event-und-logs-pruefen.md)
