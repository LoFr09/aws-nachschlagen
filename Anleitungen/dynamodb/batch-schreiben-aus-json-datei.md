[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Viele Items aus einer JSON-Datei schreiben

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, batch-write-item, batch write, viele items, json datei, daten laden, testdaten, seed, UnprocessedItems, batch_writer, boto3, 25 items, float types are not supported

## Ziel
Viele Items auf einmal in `Bestellungen` laden. Bis 25 Items mit der CLI, darüber mit einem kleinen Python-Skript.

## Voraussetzungen
- Tabelle `Bestellungen` mit `kundeId` und `bestellId`: [tabelle-mit-partition-sort-key-und-gsi.md](tabelle-mit-partition-sort-key-und-gsi.md).
- Recht `dynamodb:BatchWriteItem` auf die Tabelle.

## Schritte in der Konsole
Mehrere Items auf einmal gehen nicht über das Formular. Am einfachsten in CloudShell:
1. Konsole oben → **CloudShell** öffnen.
2. **Actions** → **Upload file** → JSON-Datei wählen.
3. Weiter mit der CLI.

## Schritte mit der CLI
**Bis 25 Items** (DynamoDB-JSON mit Typen):
```bash
cat > batch.json <<'EOF'
{
  "Bestellungen": [
    { "PutRequest": { "Item": {
      "kundeId": { "S": "K-1" }, "bestellId": { "S": "B-301" }, "betrag": { "N": "49.9" } } } },
    { "PutRequest": { "Item": {
      "kundeId": { "S": "K-2" }, "bestellId": { "S": "B-302" }, "betrag": { "N": "120" } } } }
  ]
}
EOF
aws dynamodb batch-write-item --request-items file://batch.json
```
Erwartet: `"UnprocessedItems": {}`. Steht dort etwas, genau diesen Teil nochmals senden.

**Beliebig viele Items** (normales JSON). Das Skript teilt selbst auf und wiederholt, was nicht durchging. Es braucht `boto3` (`python3 -m pip install boto3`).
```bash
cat > daten.json <<'EOF'
[
  { "kundeId": "K-3", "bestellId": "B-303", "betrag": 15.5, "status": "neu" },
  { "kundeId": "K-3", "bestellId": "B-304", "betrag": 80, "status": "bezahlt" }
]
EOF

cat > laden.py <<'EOF'
import json
from decimal import Decimal
import boto3

tabelle = boto3.resource("dynamodb", region_name="eu-central-1").Table("Bestellungen")

with open("daten.json", encoding="utf-8") as f:
    items = json.load(f, parse_float=Decimal)    # DynamoDB nimmt kein float

with tabelle.batch_writer() as batch:
    for item in items:
        batch.put_item(Item=item)

print(len(items), "Items geschrieben")
EOF
python3 laden.py
```

## Prüfen, ob es geht
```bash
aws dynamodb query --table-name Bestellungen \
  --key-condition-expression "kundeId = :k" \
  --expression-attribute-values '{":k":{"S":"K-3"}}' --query Count
# erwartet: 2
```

## Typische Fehler
- `… Member must have length less than or equal to 25` → zu viele Items pro Aufruf, Python-Skript nehmen.
- `Provided list of item keys contains duplicates` → derselbe Schlüssel zweimal im Aufruf.
- `Float types are not supported` → `parse_float=Decimal` fehlt.
- Alte Items sind überschrieben → Batch kennt keine Bedingungen, dafür [einzeln mit Bedingung schreiben](bedingtes-schreiben-gegen-ueberschreiben.md).

## Aufräumen
```bash
cat > weg.json <<'EOF'
{
  "Bestellungen": [
    { "DeleteRequest": { "Key": { "kundeId": { "S": "K-1" }, "bestellId": { "S": "B-301" } } } },
    { "DeleteRequest": { "Key": { "kundeId": { "S": "K-2" }, "bestellId": { "S": "B-302" } } } },
    { "DeleteRequest": { "Key": { "kundeId": { "S": "K-3" }, "bestellId": { "S": "B-303" } } } },
    { "DeleteRequest": { "Key": { "kundeId": { "S": "K-3" }, "bestellId": { "S": "B-304" } } } }
  ]
}
EOF
aws dynamodb batch-write-item --request-items file://weg.json
```

## Mehr dazu
- [AWS: batch-write-item](https://docs.aws.amazon.com/cli/latest/reference/dynamodb/batch-write-item.html)
- [Grosse CSV-Dateien aus S3 importieren](import-aus-s3-csv.md)
