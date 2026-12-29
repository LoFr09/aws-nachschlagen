[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Funktion speichert Dateien in S3 (Lambda)

## Ziel
Lambda führt deinen Code aus, ohne Server. Jeder Aufruf legt eine Datei in einem privaten Bucket (Ablage in S3) unter `reports/` ab. Die Funktion darf nur das und Logs schreiben.

## Schritte
1. **S3:** Bucket erstellen, «Gesamten öffentlichen Zugriff blockieren» eingeschaltet lassen.
2. **IAM > Richtlinien:** Policy als JSON anlegen. Text aus [Funktion darf Dateien in S3 speichern](../../Policy/lambda/funktion-darf-dateien-in-s3-speichern.md), dann `REGION`, `KONTO-ID`, `FUNKTION` und `BUCKET` ersetzen.
3. **IAM > Rollen:** AWS-Service **Lambda** wählen, diese Policy anhängen.
4. **Lambda > Funktion erstellen:** Python, vorhandene Rolle wählen. Der Name muss gleich sein wie `FUNKTION` in der Policy.
5. Code aus [Python: Datei in S3 ablegen](../../Policy/lambda/code-datei-in-s3-speichern.md) einfügen, Bucket und Text anpassen, **Deploy**.
6. **Test** mit leerem Ereignis `{}`.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| anderer Ordner, z. B. `logs/` | in der Policy **und** im Code |
| Datei lesen statt schreiben | [Policy](../../Policy/lambda/funktion-darf-dateien-aus-s3-lesen.md) und [Code](../../Policy/lambda/code-datei-aus-s3-lesen.md) zum Lesen |
| in eine Tabelle schreiben | [Policy](../../Policy/lambda/funktion-darf-tabelle-lesen-und-schreiben.md) und [Code](../../Policy/lambda/code-eintrag-in-tabelle-speichern.md) für DynamoDB |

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
[Lambda einfach erklärt](../lambda/einfach-erklaert.md) · [Funktion mit eigener Rolle](../lambda/funktion-erstellen-mit-rolle.md) · [Test und Logs prüfen](../lambda/funktion-testen-und-fehler-lesen.md)

---

**Dienst:** Lambda, IAM, S3 · **Stichwörter:** lambda, python, s3, putobject, ausführungsrolle, execution role, least privilege, reports, präfix, block public access, test event, accessdenied, S3-Bucket
