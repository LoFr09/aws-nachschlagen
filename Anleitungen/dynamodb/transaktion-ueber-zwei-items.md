[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Zwei Items in einer Transaktion ändern

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, transaktion, transaction, transact-write-items, TransactWriteItems, alles oder nichts, acid, atomar, TransactionCanceledException, ConditionalCheckFailed, client request token, lagerbestand

## Ziel
Eine Bestellung anlegen **und** den Lagerbestand um 1 senken. Entweder passiert beides oder nichts.

## Voraussetzungen
- Tabelle `Bestellungen` mit `kundeId` und `bestellId`: [tabelle-mit-partition-sort-key-und-gsi.md](tabelle-mit-partition-sort-key-und-gsi.md).
- Rechte `dynamodb:PutItem` und `dynamodb:UpdateItem` auf beide Tabellen.

## Schritte in der Konsole
Transaktionen gehen nur über CLI oder Code. Die zweite Tabelle anlegen:
1. DynamoDB → **Tables** → **Create table**.
2. Name `Lager`, Partition key `artikelId` (String) → **Create table**.

## Schritte mit der CLI
```bash
# 1. Zweite Tabelle mit einem Artikel, Bestand 1
aws dynamodb create-table --table-name Lager \
  --attribute-definitions AttributeName=artikelId,AttributeType=S \
  --key-schema AttributeName=artikelId,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST
aws dynamodb wait table-exists --table-name Lager
aws dynamodb put-item --table-name Lager \
  --item '{"artikelId":{"S":"A-7"},"bestand":{"N":"1"}}'

# 2. Transaktion schreiben
cat > transaktion.json <<'EOF'
[
  {
    "Put": {
      "TableName": "Bestellungen",
      "Item": {
        "kundeId": { "S": "K-1" },
        "bestellId": { "S": "B-200" },
        "artikelId": { "S": "A-7" },
        "status": { "S": "neu" }
      },
      "ConditionExpression": "attribute_not_exists(kundeId)"
    }
  },
  {
    "Update": {
      "TableName": "Lager",
      "Key": { "artikelId": { "S": "A-7" } },
      "UpdateExpression": "SET bestand = bestand - :eins",
      "ConditionExpression": "bestand >= :eins",
      "ExpressionAttributeValues": { ":eins": { "N": "1" } }
    }
  }
]
EOF

# 3. Ausführen
aws dynamodb transact-write-items --transact-items file://transaktion.json
```

## Prüfen, ob es geht
```bash
aws dynamodb get-item --table-name Lager --key '{"artikelId":{"S":"A-7"}}' --consistent-read
# erwartet: bestand "0"

# Zweite Bestellung bei Bestand 0
sed 's/B-200/B-201/' transaktion.json > transaktion2.json
aws dynamodb transact-write-items --transact-items file://transaktion2.json
# erwartet: TransactionCanceledException ... [None, ConditionalCheckFailed]

aws dynamodb get-item --table-name Bestellungen \
  --key '{"kundeId":{"S":"K-1"},"bestellId":{"S":"B-201"}}'
# erwartet: keine Ausgabe, die Bestellung wurde nicht angelegt
```

## Typische Fehler
- `TransactionCanceledException` → die Liste in der Meldung lesen, die Position zeigt, welche Aktion gescheitert ist.
- `TransactionConflict` in der Liste → ein anderer Aufruf ändert gerade dasselbe Item, nochmals versuchen.
- `ValidationException` wegen mehrerer Operationen auf ein Item → jedes Item darf nur einmal vorkommen, Bedingung direkt in `Put` oder `Update` schreiben.
- Zu gross → höchstens 100 Aktionen und 4 MB, alles im selben Konto und in derselben Region.

## Aufräumen
```bash
aws dynamodb delete-item --table-name Bestellungen \
  --key '{"kundeId":{"S":"K-1"},"bestellId":{"S":"B-200"}}'
aws dynamodb delete-table --table-name Lager
```

## Mehr dazu
- [AWS: Transaktionen](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html)
- [Bedingtes Schreiben](bedingtes-schreiben-gegen-ueberschreiben.md)
