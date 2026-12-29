[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Nur schreiben, wenn eine Bedingung stimmt

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, condition expression, bedingtes schreiben, conditional write, attribute_not_exists, überschreiben verhindern, optimistic locking, version, ConditionalCheckFailedException, the conditional request failed

## Ziel
Normal überschreibt DynamoDB einen Eintrag ohne Warnung. Mit einer Bedingung schreibt es nur, wenn alles stimmt.

## Voraussetzungen
[Tabelle `Bestellungen`](tabelle-mit-partition-sort-key-und-gsi.md)

## Schritte in der Konsole
1. DynamoDB → links **PartiQL editor** (SQL für DynamoDB).
2. Nur anlegen, wenn es den Eintrag noch nicht gibt → **Run**:
```sql
INSERT INTO "Bestellungen" VALUE {'kundeId':'K-1','bestellId':'B-100','status':'neu','version':1}
```
3. Nur ändern, wenn der Status noch `neu` ist → **Run**:
```sql
UPDATE "Bestellungen" SET "status"='bezahlt'
WHERE kundeId='K-1' AND bestellId='B-100' AND "status"='neu'
```

**In einer Lambda** (Python) sieht dasselbe so aus. Die Rolle braucht `dynamodb:PutItem`.
```python
import boto3
from botocore.exceptions import ClientError

tabelle = boto3.resource("dynamodb").Table("Bestellungen")

def lambda_handler(event, context):
    try:
        tabelle.put_item(
            Item={"kundeId": "K-1", "bestellId": "B-100", "status": "neu"},
            ConditionExpression="attribute_not_exists(kundeId)")
        return "angelegt"
    except ClientError as e:
        if e.response["Error"]["Code"] == "ConditionalCheckFailedException":
            return "gibt es schon"
        raise
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| zwei Benutzer gleichzeitig | Versionsnummer: `SET version=2 … WHERE … AND version=1` |
| nur wenn genug da ist | `AND bestand >= 1` |
| zwei Einträge zusammen | [Transaktion](transaktion-ueber-zwei-items.md) |

## Prüfen
1. Schritt 2 nochmals: `DuplicateItemException`. Das ist richtig so.
2. Schritt 3 nochmals: `ConditionalCheckFailedException`. Auch richtig.

## Typische Fehler
- Bedingung stimmt nie → `1` (Zahl) ist nicht `'1'` (Text).
- «reserved keyword» in Python → `#s` statt `status`, mit `ExpressionAttributeNames={"#s": "status"}`.
- Trotzdem überschrieben → **Create item** und Batch prüfen deine Bedingung nicht.

## Aufräumen
Eintrag unter **Explore table items** löschen. Die Tabelle kostet nach Datenmenge.

## Mehr dazu
[DynamoDB einfach erklärt](einfach-erklaert.md) · [Policy: Lambda auf DynamoDB](../../Policy/lambda/lambda-dynamodb.md) · [AWS: Bedingungen](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) · [AWS: PartiQL](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ql-reference.update.html)
