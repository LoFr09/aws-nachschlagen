[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Items per CLI schreiben, lesen, abfragen, ändern und löschen

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, item, put-item, get-item, query, scan, update-item, delete-item, batch-write-item, key-condition-expression, begins_with, gsi abfragen, expression-attribute-names, reserved word, condition-expression

## Ziel
Bestellungen in die Tabelle `Bestellungen` schreiben, gezielt lesen, nach Kunde und nach Status (über den GSI) abfragen, ändern und löschen.

## Voraussetzungen
Tabelle `Bestellungen` mit `kundeId`/`bestellId` und GSI `status-index` (`status`/`bestellDatum`), siehe [tabelle-mit-partition-sort-key-und-gsi.md](tabelle-mit-partition-sort-key-und-gsi.md).

## Schritte in der Konsole
1. DynamoDB → Tables → `Bestellungen` → die Ansicht zum Durchsuchen der Items öffnen (Explore items).
2. Item anlegen: Schlüssel `kundeId` und `bestellId` sind Pflicht, weitere Attribute mit Typ hinzufügen.
3. Abfragen: von Scan auf Query umstellen, Partition key eintragen. Für den Index statt der Tabelle `status-index` auswählen.

Die genauen Button-Namen habe ich nicht in der Doku nachgelesen. Im Wettkampf ist die CLI hier schneller und eindeutiger.

## Schritte mit der CLI
Jeder Wert hat einen Typ: `S` String, `N` Number (Zahl als String geschrieben), `BOOL`, `L` Liste, `M` Map.
```bash
TABLE=Bestellungen

# 1. Ein Item schreiben (aus Datei, damit die Shell nichts an den Anfuehrungszeichen kaputt macht)
cat > item1.json <<'EOF'
{
  "kundeId":      {"S": "K-100"},
  "bestellId":    {"S": "2026-12-04#B-1001"},
  "status":       {"S": "OFFEN"},
  "bestellDatum": {"S": "2026-12-04"},
  "betrag":       {"N": "49.90"}
}
EOF
python3 -m json.tool item1.json > /dev/null && echo "JSON ok"
aws dynamodb put-item --table-name $TABLE --item file://item1.json

# 2. Nur schreiben, wenn es den Schluessel noch nicht gibt (sonst ueberschreibt put-item)
aws dynamodb put-item --table-name $TABLE --item file://item1.json \
  --condition-expression "attribute_not_exists(kundeId)"
# beim zweiten Mal: ConditionalCheckFailedException, das ist hier gewollt

# 3. Mehrere Items auf einmal
cat > batch.json <<'EOF'
{
  "Bestellungen": [
    {"PutRequest": {"Item": {
      "kundeId": {"S": "K-100"}, "bestellId": {"S": "2026-12-05#B-1002"},
      "status": {"S": "VERSANDT"}, "bestellDatum": {"S": "2026-12-05"}, "betrag": {"N": "15"}}}},
    {"PutRequest": {"Item": {
      "kundeId": {"S": "K-200"}, "bestellId": {"S": "2026-12-05#B-1003"},
      "status": {"S": "OFFEN"}, "bestellDatum": {"S": "2026-12-05"}, "betrag": {"N": "120"}}}}
  ]
}
EOF
python3 -m json.tool batch.json > /dev/null && echo "JSON ok"
aws dynamodb batch-write-item --request-items file://batch.json
# Ausgabe "UnprocessedItems": {} heisst: alles geschrieben

# 4. Ein Item lesen (vollstaendiger Schluessel: Partition + Sort Key)
aws dynamodb get-item --table-name $TABLE \
  --key '{"kundeId": {"S": "K-100"}, "bestellId": {"S": "2026-12-04#B-1001"}}'

# 5. Query: alle Bestellungen von K-100 im Dezember 2026
cat > werte.json <<'EOF'
{":k": {"S": "K-100"}, ":p": {"S": "2026-12"}}
EOF
python3 -m json.tool werte.json > /dev/null && echo "JSON ok"
aws dynamodb query --table-name $TABLE \
  --key-condition-expression "kundeId = :k AND begins_with(bestellId, :p)" \
  --expression-attribute-values file://werte.json

# 6. Query ueber den GSI: alle offenen Bestellungen, neueste zuerst.
#    "status" ist ein reserviertes Wort, darum der Platzhalter #s
aws dynamodb query --table-name $TABLE --index-name status-index \
  --key-condition-expression "#s = :s" \
  --expression-attribute-names '{"#s": "status"}' \
  --expression-attribute-values '{":s": {"S": "OFFEN"}}' \
  --no-scan-index-forward

# 7. Item aendern: Status setzen, neue Werte zurueckgeben
aws dynamodb update-item --table-name $TABLE \
  --key '{"kundeId": {"S": "K-100"}, "bestellId": {"S": "2026-12-04#B-1001"}}' \
  --update-expression "SET #s = :s" \
  --expression-attribute-names '{"#s": "status"}' \
  --expression-attribute-values '{":s": {"S": "VERSANDT"}}' \
  --return-values ALL_NEW

# 8. Item loeschen
aws dynamodb delete-item --table-name $TABLE \
  --key '{"kundeId": {"S": "K-200"}, "bestellId": {"S": "2026-12-05#B-1003"}}'

# 9. Alles zaehlen (Scan liest die ganze Tabelle, nur fuer kleine Tabellen)
aws dynamodb scan --table-name $TABLE --select COUNT
```

## Prüfen, ob es geht
```bash
aws dynamodb query --table-name Bestellungen --index-name status-index \
  --key-condition-expression "#s = :s" \
  --expression-attribute-names '{"#s": "status"}' \
  --expression-attribute-values '{":s": {"S": "VERSANDT"}}' \
  --query 'Count'
# erwartet nach den Schritten oben: 2
```

## Typische Fehler
- `ValidationException` mit «reserved keyword» → Attributname wie `status`, `name`, `date`, `ttl`, `user`, `count` direkt im Ausdruck → Platzhalter `#s` mit `--expression-attribute-names`.
- `get-item` meldet, der Schlüssel passe nicht zum Schema → Sort Key fehlt oder Typ falsch → beide Schlüsselteile mit dem richtigen Typ angeben.
- Zahl wird abgelehnt → `{"N": 49.90}` ohne Anführungszeichen → Zahlen als String: `{"N": "49.90"}`.
- Query findet nichts → Wert hat ein Leerzeichen oder andere Schreibweise (`offen` statt `OFFEN`) → Werte sind case sensitive.
- `get-item` auf den Index geht nicht → GetItem funktioniert nur auf der Tabelle → auf dem Index `query` benutzen.
- Filter in Query statt Key Condition → `--filter-expression` wirkt erst nach dem Lesen, `ScannedCount` bleibt hoch → was geht, in die `--key-condition-expression`.
- Shell zerlegt JSON → doppelte statt einfache Anführungszeichen um das JSON → JSON in einfache Anführungszeichen oder in eine Datei mit `file://`.

## Aufräumen
Testitems mit `delete-item` löschen oder die ganze Tabelle löschen (siehe [tabelle-mit-partition-sort-key-und-gsi.md](tabelle-mit-partition-sort-key-und-gsi.md)). Lokale JSON-Dateien löschen.

## Passende Policys
- [../../Policy/dynamodb/dynamodb-voll-eine-tabelle.md](../../Policy/dynamodb/dynamodb-voll-eine-tabelle.md)
- [../../Policy/dynamodb/dynamodb-nur-lesen.md](../../Policy/dynamodb/dynamodb-nur-lesen.md)
- [../../Policy/dynamodb/dynamodb-ohne-loeschen.md](../../Policy/dynamodb/dynamodb-ohne-loeschen.md)
- [../../Policy/dynamodb/dynamodb-nur-eigene-eintraege.md](../../Policy/dynamodb/dynamodb-nur-eigene-eintraege.md)
- [../../Policy/lambda/python-dynamodb-put.md](../../Policy/lambda/python-dynamodb-put.md)
- [../../Policy/lambda/python-dynamodb-get.md](../../Policy/lambda/python-dynamodb-get.md)
