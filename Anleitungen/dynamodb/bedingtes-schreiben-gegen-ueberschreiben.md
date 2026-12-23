[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Nur schreiben, wenn eine Bedingung stimmt

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, condition expression, bedingtes schreiben, conditional write, attribute_not_exists, überschreiben verhindern, optimistic locking, version, ConditionalCheckFailedException, the conditional request failed

## Ziel
Ein bestehendes Item wird nicht überschrieben, und eine Änderung greift nur, wenn der alte Wert noch stimmt.

## Voraussetzungen
Tabelle `Bestellungen` mit `kundeId` und `bestellId`: [tabelle-mit-partition-sort-key-und-gsi.md](tabelle-mit-partition-sort-key-und-gsi.md).

## Schritte in der Konsole
Bedingungen gehen nur über CLI oder Code. In der Konsole kannst du das Ergebnis ansehen:
1. DynamoDB → **Tables** → `Bestellungen`.
2. **Explore table items**.

## Schritte mit der CLI
**1. Nur anlegen, wenn es das Item noch nicht gibt**
```bash
aws dynamodb put-item --table-name Bestellungen \
  --item '{"kundeId":{"S":"K-1"},"bestellId":{"S":"B-100"},"status":{"S":"neu"},"version":{"N":"1"}}' \
  --condition-expression "attribute_not_exists(kundeId)"
```
`kundeId` genügt: Geprüft wird das Item mit genau diesem Partition Key und Sort Key.

**2. Nur ändern, wenn der Status noch `neu` ist**
```bash
aws dynamodb update-item --table-name Bestellungen \
  --key '{"kundeId":{"S":"K-1"},"bestellId":{"S":"B-100"}}' \
  --update-expression "SET #s = :bezahlt" \
  --condition-expression "#s = :neu" \
  --expression-attribute-names '{"#s":"status"}' \
  --expression-attribute-values '{":bezahlt":{"S":"bezahlt"},":neu":{"S":"neu"}}'
```
**3. Nur ändern, wenn niemand dazwischen geschrieben hat (Version)**
```bash
aws dynamodb update-item --table-name Bestellungen \
  --key '{"kundeId":{"S":"K-1"},"bestellId":{"S":"B-100"}}' \
  --update-expression "SET #s = :versendet, version = :neu" \
  --condition-expression "version = :alt" \
  --expression-attribute-names '{"#s":"status"}' \
  --expression-attribute-values '{":versendet":{"S":"versendet"},":alt":{"N":"1"},":neu":{"N":"2"}}'
```
In Python (Lambda):
```python
import boto3
from botocore.exceptions import ClientError

tabelle = boto3.resource("dynamodb").Table("Bestellungen")

def anlegen(item):
    try:
        tabelle.put_item(Item=item, ConditionExpression="attribute_not_exists(kundeId)")
        return True
    except ClientError as e:
        if e.response["Error"]["Code"] == "ConditionalCheckFailedException":
            return False    # gibt es schon
        raise
```

## Prüfen, ob es geht
Schritt 1 nochmals ausführen. Erwartet: `ConditionalCheckFailedException ... The conditional request failed`. Dann:
```bash
aws dynamodb get-item --table-name Bestellungen --consistent-read \
  --key '{"kundeId":{"S":"K-1"},"bestellId":{"S":"B-100"}}'
# erwartet: status "versendet", version "2"
```

## Typische Fehler
- `ConditionalCheckFailedException` → kein Defekt, die Bedingung stimmt nicht. Im Code abfangen.
- `Attribute name is a reserved keyword` → Namen wie `status` über `#s` ansprechen.
- `update-item` legt ein neues Item an → Key falsch geschrieben, `attribute_exists(kundeId)` als Bedingung ergänzen.
- Bedingung stimmt nie → Typ falsch, `{"N":"1"}` ist nicht `{"S":"1"}`.

## Aufräumen
```bash
aws dynamodb delete-item --table-name Bestellungen \
  --key '{"kundeId":{"S":"K-1"},"bestellId":{"S":"B-100"}}'
```

## Mehr dazu
- [AWS: Condition Expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)
- [Mehrere Items zusammen ändern](transaktion-ueber-zwei-items.md)
