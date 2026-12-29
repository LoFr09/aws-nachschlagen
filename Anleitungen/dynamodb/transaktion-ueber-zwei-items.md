[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Zwei Items in einer Transaktion ändern

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, transaktion, transaction, transact-write-items, TransactWriteItems, alles oder nichts, acid, atomar, TransactionCanceledException, ConditionalCheckFailed, client request token, lagerbestand

## Ziel
Bestellung anlegen **und** Lagerbestand senken. Entweder passiert beides oder nichts. Das heisst Transaktion.

## Voraussetzungen
[Tabelle `Bestellungen`](tabelle-mit-partition-sort-key-und-gsi.md)

## Schritte in der Konsole
Eine Transaktion braucht Code. Hier läuft er in einer Lambda.
1. DynamoDB → **Create table** → Name `Lager`, Partition key `artikelId` (String) → **Create table**.
2. `Lager` → **Explore table items** → **Create item**: `artikelId` = `A-7`, dazu **Number** `bestand` = `1`.
3. [Lambda anlegen](../lambda/funktion-mit-eigener-rolle-erstellen.md), Name `bestellen`, Python.
4. Lambda → **Configuration** → **Permissions** → Rolle anklicken → **Add permissions** → **Create inline policy** → **JSON**:
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["dynamodb:PutItem", "dynamodb:UpdateItem"],
    "Resource": [
      "arn:aws:dynamodb:eu-central-1:111122223333:table/Bestellungen",
      "arn:aws:dynamodb:eu-central-1:111122223333:table/Lager"
    ]
  }]
}
```
5. Code einfügen → **Deploy**:
```python
import boto3

db = boto3.client("dynamodb")

def lambda_handler(event, context):
    db.transact_write_items(TransactItems=[
        {"Put": {
            "TableName": "Bestellungen",
            "Item": {"kundeId": {"S": "K-1"}, "bestellId": {"S": event["bestellId"]}, "status": {"S": "neu"}},
            "ConditionExpression": "attribute_not_exists(kundeId)"}},
        {"Update": {
            "TableName": "Lager",
            "Key": {"artikelId": {"S": "A-7"}},
            "UpdateExpression": "SET bestand = bestand - :eins",
            "ConditionExpression": "bestand >= :eins",
            "ExpressionAttributeValues": {":eins": {"N": "1"}}}},
    ])
    return "ok"
```
6. Reiter **Test** → Event `{"bestellId": "B-200"}` → **Test**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Geld von Konto A zu B | zweimal `Update`, einmal minus, einmal plus |
| löschen und anlegen | `Delete` und `Put` |

## Prüfen
1. `Lager` zeigt `bestand` = `0`.
2. Test mit `B-201`: `TransactionCanceledException`. In `Bestellungen` fehlt `B-201`. Richtig so.

## Typische Fehler
- `TransactionCanceledException` → die Liste in der Meldung zeigt, welcher Teil scheiterte.
- `TransactionConflict` → jemand ändert denselben Eintrag, nochmals versuchen.
- `ValidationException` → derselbe Eintrag kommt zweimal vor.
- Zu gross → höchstens 100 Aktionen und 4 MB.

## Aufräumen
Lambda, ihre Rolle, `Lager` und den Eintrag `B-200` löschen.

## Mehr dazu
[DynamoDB einfach erklärt](einfach-erklaert.md) · [Bedingtes Schreiben](bedingtes-schreiben-gegen-ueberschreiben.md) · [AWS: Transaktionen](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html)
