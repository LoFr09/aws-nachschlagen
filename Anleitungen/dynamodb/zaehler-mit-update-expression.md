[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Zähler hochzählen ohne vorher zu lesen

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, zähler, counter, atomic counter, update expression, add, set, if_not_exists, hochzählen, inkrementieren, besucherzähler, update-item, return-values, UPDATED_NEW

## Ziel
Ein Zähler steigt bei jedem Aufruf um 1. Auch bei vielen gleichzeitigen Aufrufen geht keiner verloren.

## Voraussetzungen
Recht `dynamodb:UpdateItem` auf die Tabelle `Zaehler`, sie wird hier angelegt.

## Schritte in der Konsole
Hochzählen geht nur über CLI oder Code. Tabelle anlegen:
1. DynamoDB → **Tables** → **Create table**.
2. Name `Zaehler`, Partition key `seite` (String) → **Create table**.

## Schritte mit der CLI
```bash
# 1. Tabelle
aws dynamodb create-table --table-name Zaehler \
  --attribute-definitions AttributeName=seite,AttributeType=S \
  --key-schema AttributeName=seite,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST
aws dynamodb wait table-exists --table-name Zaehler

# 2. Um 1 erhöhen. Fehlt das Item, entsteht es mit dem Wert 1.
aws dynamodb update-item --table-name Zaehler \
  --key '{"seite":{"S":"start"}}' \
  --update-expression "ADD besuche :eins" \
  --expression-attribute-values '{":eins":{"N":"1"}}' \
  --return-values UPDATED_NEW

# 3. Verringern, aber nie unter 0
aws dynamodb update-item --table-name Zaehler \
  --key '{"seite":{"S":"start"}}' \
  --update-expression "SET besuche = besuche - :eins" \
  --condition-expression "besuche >= :eins" \
  --expression-attribute-values '{":eins":{"N":"1"}}' \
  --return-values UPDATED_NEW
```
In Lambda (Umgebungsvariable `TABELLE` = `Zaehler`):
```python
import json
import os
import boto3

tabelle = boto3.resource("dynamodb").Table(os.environ["TABELLE"])

def handler(event, context):
    antwort = tabelle.update_item(
        Key={"seite": "start"},
        UpdateExpression="ADD besuche :eins",
        ExpressionAttributeValues={":eins": 1},
        ReturnValues="UPDATED_NEW",
    )
    return {"statusCode": 200, "body": json.dumps({"besuche": int(antwort["Attributes"]["besuche"])})}
```

## Prüfen, ob es geht
```bash
for i in $(seq 1 10); do
  aws dynamodb update-item --table-name Zaehler --key '{"seite":{"S":"test"}}' \
    --update-expression "ADD besuche :eins" \
    --expression-attribute-values '{":eins":{"N":"1"}}' &
done; wait
aws dynamodb get-item --table-name Zaehler --key '{"seite":{"S":"test"}}' --consistent-read
# erwartet: besuche "10"
```

## Typische Fehler
- `An operand in the update expression has an incorrect data type` → Attribut ist ein String, als `N` speichern.
- `The provided expression refers to an attribute that does not exist` → `SET x = x + :eins` auf ein neues Item, stattdessen `ADD x :eins` nehmen.
- Zähler zu hoch → ein Aufruf wurde nach einem Timeout wiederholt und zählt doppelt.
- `Decimal is not JSON serializable` in Lambda → Wert mit `int()` umwandeln.
- Zähler zu tief → Code liest zuerst und schreibt dann, stattdessen `update-item` nehmen.

## Aufräumen
```bash
aws dynamodb delete-table --table-name Zaehler
```

## Mehr dazu
- [AWS: Update Expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.UpdateExpressions.html)
- [Bedingtes Schreiben](bedingtes-schreiben-gegen-ueberschreiben.md)
- [Policy: Lambda auf DynamoDB](../../Policy/lambda/lambda-dynamodb.md)
