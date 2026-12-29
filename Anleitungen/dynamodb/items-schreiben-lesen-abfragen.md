[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Items schreiben, lesen, abfragen, ändern und löschen

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, item, put-item, get-item, query, scan, update-item, delete-item, batch-write-item, key-condition-expression, begins_with, gsi abfragen, expression-attribute-names, reserved word, condition-expression

## Ziel
Du schreibst Einträge (Items) in eine Tabelle, suchst sie, änderst und löschst sie. Alles geht in der Konsole.

## Voraussetzungen
[Tabelle `Bestellungen` mit `status-index`](tabelle-mit-partition-sort-key-und-gsi.md)

## Schritte in der Konsole
**Schreiben**
1. DynamoDB → **Tables** → `Bestellungen` → **Explore table items** → **Create item**.
2. `kundeId` = `K-100`, `bestellId` = `2026-12-04#B-1001`.
3. **Add new attribute** → **String** → `status` = `OFFEN`. Genauso `bestellDatum` = `2026-12-04`.
4. **Add new attribute** → **Number** → `betrag` = `49.90` → **Create item**.

**Suchen**
1. **Scan or query items** → **Query**.
2. Partition key `K-100` → **Run**.
3. Nach Status: statt der Tabelle `status-index` wählen, Partition key `OFFEN` → **Run**.

**Ändern:** Eintrag anklicken, Wert ändern, speichern. **Löschen:** Eintrag ankreuzen → **Actions** → **Delete items**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nur Dezember | Sort key: **Begins with** `2026-12` |
| neueste zuerst | absteigend sortieren |
| alle Einträge zeigen | **Scan** (liest die ganze Tabelle, teuer) |
| mit SQL | links **PartiQL editor**: `SELECT * FROM "Bestellungen" WHERE kundeId='K-100'` |
| viele auf einmal | [Batch aus JSON](batch-schreiben-aus-json-datei.md) |

## Prüfen
**Query** mit `K-100` zeigt deinen Eintrag.

## Typische Fehler
- Nichts gefunden → `offen` ist nicht `OFFEN`. Auch Leerzeichen zählen.
- Im Index fehlt der Eintrag → `status` oder `bestellDatum` fehlt, oder kurz warten.
- Im Code «reserved keyword» → `status` über einen Platzhalter `#s` ansprechen.

## Aufräumen
Einträge oder die ganze Tabelle löschen. Gespeicherte Daten kosten.

## Mehr dazu
[DynamoDB einfach erklärt](einfach-erklaert.md) · [Python: schreiben](../../Policy/lambda/python-dynamodb-put.md) · [Python: lesen](../../Policy/lambda/python-dynamodb-get.md) · [Policy: nur lesen](../../Policy/dynamodb/dynamodb-nur-lesen.md) · [Policy: nur eigene Einträge](../../Policy/dynamodb/dynamodb-nur-eigene-eintraege.md)
