[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Logs sofort an eine Lambda-Funktion schicken (Subscription Filter)

**Dienst:** CloudWatch Logs, Lambda, IAM · **Stichwörter:** subscription filter, put-subscription-filter, log verarbeiten, awslogs, base64, gzip, logs.amazonaws.com, add-permission, Could not execute the lambda function

## Ziel
Jede neue Log-Zeile mit `ERROR` aus `/firma/app` geht sofort an die Lambda-Funktion `fehler-melder`.

## Voraussetzungen
Log Group (Ordner für Logs) `/firma/app`.

## Schritte in der Konsole
1. Lambda → **Create function** → Name `fehler-melder`, Runtime Python → **Create function**.
2. Reiter **Code** → Code einfügen → **Deploy**:

```python
import base64, gzip, json

def lambda_handler(event, context):
    roh = base64.b64decode(event["awslogs"]["data"])
    paket = json.loads(gzip.decompress(roh))
    if paket["messageType"] != "DATA_MESSAGE":
        return
    for eintrag in paket["logEvents"]:
        print("GEFUNDEN", paket["logGroup"], eintrag["message"])
```

3. CloudWatch → **Log groups** → `/firma/app`.
4. **Actions** → **Subscription filters** → **Create Lambda subscription filter**.
5. **Lambda function:** `fehler-melder`.
6. **Log format:** `Other`, **Subscription filter pattern** `ERROR`, Name `fehler-an-lambda`.
7. **Start streaming**. Die Erlaubnis zum Aufrufen setzt die Konsole selbst.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Alle Zeilen | Muster leer lassen |
| Eines von zwei Wörtern | `?ERROR ?Exception` |
| Logs einer Lambda-Funktion | Log Group `/aws/lambda/NAME` |
| Nur zählen | [Metric Filter](metric-filter-aus-logs.md) |

## Prüfen
Lass die App eine Zeile mit `ERROR` schreiben. Danach steht in der Log Group `/aws/lambda/fehler-melder` eine Zeile mit `GEFUNDEN`.

## Typische Fehler
- Endlose Aufrufe und Kosten → nie die **eigene** Log Group der Funktion wählen.
- Nichts kommt an → `error` ist nicht `ERROR`.
- `Could not execute the lambda function` → Filter löschen und in der Konsole neu anlegen.
- `LimitExceededException` → zu viele Filter, einen alten löschen.

## Aufräumen
Zuerst den Filter, dann die Funktion, ihre Log Group und ihre Rolle löschen.

## Mehr dazu
[CloudWatch einfach erklärt](einfach-erklaert.md) · [Policy: Lambda-Logs](../../Policy/lambda/lambda-logs.md) · [AWS: Subscription Filters](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/SubscriptionFilters.html)
