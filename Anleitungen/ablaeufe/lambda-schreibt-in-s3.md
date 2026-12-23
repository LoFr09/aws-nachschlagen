[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda schreibt Dateien in einen privaten S3-Bucket

**Dienst:** Lambda, IAM, S3 · **Stichwörter:** lambda, python, s3, putobject, ausführungsrolle, execution role, least privilege, reports, präfix, block public access, test event, accessdenied

## Ziel

Jeder Aufruf der Funktion legt eine Datei unter `reports/` ab. Die Rolle darf nur das und Logs schreiben.

## Schritte

1. **S3:** Bucket erstellen, «Gesamten öffentlichen Zugriff blockieren» eingeschaltet lassen.
2. **IAM > Richtlinien:** eigene Policy als JSON anlegen. Text aus [Lambda: in S3 schreiben](../../Policy/lambda/lambda-s3-schreiben.md), dann `REGION`, `KONTO-ID`, `FUNKTION` und `BUCKET` ersetzen.
3. **IAM > Rollen:** AWS-Service **Lambda** wählen, die eigene Policy anhängen.
4. **Lambda > Funktion erstellen:** Python, bei der Ausführungsrolle die vorhandene Rolle wählen. Der Funktionsname muss zum Namen in der Policy passen.
5. Code aus [Python: Datei in S3 ablegen](../../Policy/lambda/python-s3-put.md) einfügen, Bucket-Name und Text anpassen, **Deploy**.
6. **Test** mit leerem Ereignis `{}`.

*Warum eine eigene Policy:* `AmazonS3FullAccess` geht zwar, erlaubt aber viel zu viel. Verlangt ist meist nur `s3:PutObject` auf `arn:aws:s3:::BUCKET/reports/*`.

## Prüfen, ob es geht

1. Der Test ist erfolgreich.
2. Im Bucket liegt unter `reports/` eine Datei mit deinem Text.
3. CloudWatch > Protokollgruppen > `/aws/lambda/FUNKTION`: `START` und `REPORT`, kein Fehler.

## Typische Fehler

- `AccessDenied` bei PutObject → Bucket-Name oder Präfix in der Policy stimmt nicht mit dem Code überein.
- Alter Code läuft → **Deploy** vergessen.
- Keine Log Group → Funktionsname in der Policy falsch oder Log-Rechte fehlen.
- Handler nicht gefunden → Datei `lambda_function.py`, Handler `lambda_function.lambda_handler`.

## Aufräumen

Funktion, Protokollgruppe, Rolle, Policy, Objekte, Bucket. Ein Bucket lässt sich nur leer löschen.

## Mehr dazu

- [Funktion mit eigener Rolle, mit CLI](../lambda/funktion-mit-eigener-rolle-erstellen.md)
- [Test-Event und Logs prüfen](../lambda/test-event-und-logs-pruefen.md)
