[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Viele Items aus einer JSON-Datei schreiben

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, batch-write-item, batch write, viele items, json datei, daten laden, testdaten, seed, UnprocessedItems, batch_writer, boto3, 25 items, float types are not supported

## Ziel
Viele Einträge auf einmal laden, statt jeden von Hand einzutippen.

## Voraussetzungen
[Tabelle `Bestellungen`](tabelle-mit-partition-sort-key-und-gsi.md)

## Schritte in der Konsole
Das Formular kann nur einen Eintrag. Darum ein kleines Skript in CloudShell (Terminal in der Konsole).
1. Oben auf **CloudShell** klicken.
2. Daten anlegen. Eine eigene Datei geht mit **Actions** → **Upload file**, Name `daten.json`.
```bash
cat > daten.json <<'EOT'
[
  { "kundeId": "K-3", "bestellId": "B-303", "betrag": 15.5, "status": "neu" },
  { "kundeId": "K-3", "bestellId": "B-304", "betrag": 80, "status": "bezahlt" }
]
EOT
```
3. Laden:
```bash
cat > laden.py <<'EOT'
import json, boto3
from decimal import Decimal

tabelle = boto3.resource("dynamodb", region_name="eu-central-1").Table("Bestellungen")
items = json.load(open("daten.json", encoding="utf-8"), parse_float=Decimal)
with tabelle.batch_writer() as batch:
    for item in items:
        batch.put_item(Item=item)
print(len(items), "Items geschrieben")
EOT
python3 laden.py
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| CSV in S3, neue Tabelle | [Import aus S3](import-aus-s3-csv.md) |
| andere Tabelle oder Region | Namen in `laden.py` ändern |
| viele löschen | `batch.delete_item(Key={...})` mit beiden Schlüsseln |

## Prüfen
**Explore table items** → **Query** mit `K-3`: zwei Einträge.

## Typische Fehler
- `ValidationException` → ein Schlüssel fehlt oder hat den falschen Typ.
- «duplicates» → derselbe Schlüssel steht zweimal in der Datei.
- `Float types are not supported` → `parse_float=Decimal` fehlt.
- Alte Einträge überschrieben → Batch warnt nicht. [Mit Bedingung schreiben](bedingtes-schreiben-gegen-ueberschreiben.md).

## Aufräumen
Einträge ankreuzen → **Actions** → **Delete items**. In CloudShell `rm daten.json laden.py`. Gespeicherte Daten kosten.

## Mehr dazu
[DynamoDB einfach erklärt](einfach-erklaert.md) · [AWS: batch-write-item](https://docs.aws.amazon.com/cli/latest/reference/dynamodb/batch-write-item.html)
