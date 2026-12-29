[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda bei S3-Upload starten (S3-Trigger)

**Dienst:** Lambda, S3 · **Stichwörter:** lambda, s3 trigger, s3 event, upload, objectcreated, event notification, bucket notification, add-permission, resource-based policy, prefix, suffix, unquote_plus

## Ziel
Wird eine Datei in den Bucket (Dateiablage) `firma-reports` geladen, startet die Funktion von selbst.

## Voraussetzungen
[Funktion `report-schreiber`](funktion-mit-eigener-rolle-erstellen.md) und Bucket in derselben Region. Soll sie die Datei lesen: Rolle mit [S3 lesen](../../Policy/lambda/lambda-s3-lesen.md).

## Schritte in der Konsole
1. Lambda → `report-schreiber` → Tab **Code** → Code einfügen → **Deploy**:

```python
from urllib.parse import unquote_plus


def lambda_handler(event, context):
    for record in event["Records"]:
        bucket = record["s3"]["bucket"]["name"]
        key = unquote_plus(record["s3"]["object"]["key"])
        print("Neue Datei:", bucket, key)
```

2. **Add trigger** → **S3** → Bucket `firma-reports`.
3. **Event types** **All object create events**.
4. **Prefix** (Anfang des Namens) `eingang/`, **Suffix** (Ende) `.csv`.
5. Hinweis **Recursive invocation** anhaken → **Add**. Das Recht für S3 setzt die Konsole selbst.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Alle Dateien | Prefix und Suffix leer |
| Nur Bilder | **Suffix** `.jpg` |
| Beim Löschen | Event type für gelöschte Objekte |
| Ergebnis speichern | [S3 schreiben](../../Policy/lambda/lambda-s3-schreiben.md), anderer Bucket |
| Datei meldet an Queue oder mehrere Ziele | [S3-Benachrichtigung](../s3/event-notification-lambda-sqs.md) |

## Prüfen
1. S3 → Bucket → Datei `test.csv` in den Ordner `eingang` hochladen.
2. Lambda → **Monitor** → **View CloudWatch logs**: `Neue Datei: firma-reports eingang/test.csv`.

## Typische Fehler
- Endlosschleife mit hohen Kosten → Funktion schreibt in denselben Bucket. Anderen Bucket nehmen.
- Nichts startet → Prefix, Suffix und Region prüfen.
- `Unable to validate the following destination configurations` → im Bucket steht ein altes Ziel, das es nicht mehr gibt. Bucket → **Properties** → **Event notifications** → löschen.
- `NoSuchKey` → im Code fehlt `unquote_plus`.

## Aufräumen
**Configuration** → **Triggers** → Trigger löschen. Danach Funktion und Bucket.

## Mehr dazu
[Lambda einfach erklärt](einfach-erklaert.md) · [Python: S3 lesen](../../Policy/lambda/python-s3-get.md) · [Python: S3 schreiben](../../Policy/lambda/python-s3-put.md) · [AWS: S3-Trigger](https://docs.aws.amazon.com/lambda/latest/dg/with-s3-example.html)
