[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda mit Test-Event aufrufen und Logs prüfen

**Dienst:** Lambda, CloudWatch Logs · **Stichwörter:** lambda, test event, testen, invoke, payload, logs, cloudwatch logs, log group, /aws/lambda, fehler finden, logs tail, accessdenied

## Ziel
Du startest die Funktion von Hand und liest im Log (Protokoll), was passiert ist. Das Test-Event sind die Daten, die sie dabei bekommt.

## Voraussetzungen
[Funktion `report-schreiber`](funktion-mit-eigener-rolle-erstellen.md). Ihre Rolle hat `AWSLambdaBasicExecutionRole`, sonst gibt es kein Log.

## Schritte in der Konsole
1. Lambda → `report-schreiber` → Tab **Test**.
2. **Create new event**, Name `test1`.
3. Bei **Event JSON** eintragen: `{"bestellung": "A-100"}`.
4. **Save**, dann **Test**.
5. Ergebnis aufklappen und den Text lesen, nicht nur die Farbe.
6. Mehr Details: Tab **Monitor** → **View CloudWatch logs** → obersten Log Stream (ein Protokoll) öffnen.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Aufruf durch S3, SQS oder API | bei **Template** die passende Vorlage wählen |
| Keine Eingabe | Event `{}` |
| Fehler in vielen Logs suchen | [Logs Insights](../cloudwatch/logs-insights-abfrage.md) |

## Prüfen
Die Antwort zeigt dein Ergebnis. Im Log stehen `START`, deine `print`-Zeilen, `END` und `REPORT` mit Dauer und Speicher.

## Typische Fehler
- `AccessDeniedException` → die Meldung nennt das fehlende Recht. Genau dieses in die Rolle.
- Log Group fehlt → Funktion lief noch nie oder der Rolle fehlen die Log-Rechte.
- `KeyError` → das Feld fehlt im Test-Event oder ist anders geschrieben.
- `Task timed out` → [Timeout erhöhen](timeout-und-speicher-einstellen.md).

## Aufräumen
CloudWatch → **Log groups** → `/aws/lambda/report-schreiber` → **Actions** → **Delete log group(s)**.

## Mehr dazu
[Lambda einfach erklärt](einfach-erklaert.md) · [Policy: Lambda-Logs](../../Policy/lambda/lambda-logs.md) · [Übung: defekte Funktion](aufgaben/funktion-kann-bucket-nicht-lesen.md) · [AWS: Testen](https://docs.aws.amazon.com/lambda/latest/dg/testing-functions.html)
