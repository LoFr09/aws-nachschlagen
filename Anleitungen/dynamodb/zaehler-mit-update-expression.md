[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Zähler hochzählen ohne vorher zu lesen

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, zähler, counter, atomic counter, update expression, add, set, if_not_exists, hochzählen, inkrementieren, besucherzähler, update-item, return-values, UPDATED_NEW

## Ziel
Ein Zähler, z. B. für Besucher. Auch bei vielen Aufrufen gleichzeitig geht keiner verloren.

## Schritte in der Konsole
1. DynamoDB → **Create table** → Name `Zaehler`, Partition key `seite` (String) → **Create table**.
2. [Lambda anlegen](../lambda/funktion-mit-eigener-rolle-erstellen.md), Name `zaehlen`, Python.
3. Lambda → **Configuration** → **Permissions** → Rolle anklicken → **Add permissions** → **Create inline policy** → **JSON**:
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "dynamodb:UpdateItem",
    "Resource": "arn:aws:dynamodb:eu-central-1:111122223333:table/Zaehler"
  }]
}
```
4. **Configuration** → **Environment variables** → `TABELLE` = `Zaehler`.
5. Code einfügen → **Deploy**:
```python
import json, os, boto3

tabelle = boto3.resource("dynamodb").Table(os.environ["TABELLE"])

def lambda_handler(event, context):
    antwort = tabelle.update_item(
        Key={"seite": "start"},
        UpdateExpression="ADD besuche :eins",
        ExpressionAttributeValues={":eins": 1},
        ReturnValues="UPDATED_NEW")
    return {"statusCode": 200, "body": json.dumps({"besuche": int(antwort["Attributes"]["besuche"])})}
```

`ADD` legt den Eintrag beim ersten Mal selbst an.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| um 5 erhöhen | `":eins": 5` |
| herunterzählen | `":eins": -1` |
| nie unter 0 | dazu `ConditionExpression="besuche > :null"` und `":null": 0` |
| über eine Webadresse | [HTTP API](../api-gateway/http-api-mit-lambda.md) davor |

## Prüfen
Reiter **Test** dreimal ausführen. Die Zahl steigt: 1, 2, 3. In `Zaehler` steht `besuche` = `3`.

## Typische Fehler
- «incorrect data type» → `besuche` ist als Text gespeichert, Eintrag löschen.
- `Decimal is not JSON serializable` → `int()` um den Wert fehlt.
- Zahl zu tief → der Code liest zuerst und schreibt dann. `ADD` nehmen.
- Zahl zu hoch → ein Aufruf wurde wiederholt und zählt doppelt.

## Aufräumen
Lambda, Rolle und Tabelle `Zaehler` löschen.

## Mehr dazu
[DynamoDB einfach erklärt](einfach-erklaert.md) · [Policy: Lambda auf DynamoDB](../../Policy/lambda/lambda-dynamodb.md) · [AWS: Update Expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.UpdateExpressions.html)
