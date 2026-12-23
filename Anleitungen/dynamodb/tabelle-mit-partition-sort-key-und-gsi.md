[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Tabelle mit Partition Key, Sort Key und GSI anlegen

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, tabelle, create-table, partition key, sort key, hash, range, gsi, global secondary index, projection, on-demand, pay_per_request, attribute definitions, key schema

## Ziel
Tabelle `Bestellungen` mit Partition Key `kundeId` und Sort Key `bestellId`, On-Demand, plus GSI `status-index` (Partition Key `status`, Sort Key `bestellDatum`), um Bestellungen nach Status abzufragen.

## Voraussetzungen
Keine. Für Tags und eigene KMS-Keys siehe Aufgabe.

## Schritte in der Konsole
1. DynamoDB → Tables → Create table.
2. Table name `Bestellungen`. Partition key `kundeId`, Typ String. Sort key `bestellId`, Typ String.
3. Table settings: nicht «Default settings», sondern die Option zum Anpassen wählen. Dann Kapazität On-demand (wenn nicht anders verlangt).
4. Im Abschnitt für Secondary indexes einen **globalen** Index anlegen (nicht local): Partition key `status` (String), Sort key `bestellDatum` (String), Index name `status-index`, Projection All (oder wie verlangt).
5. Tags setzen. Create table.
6. Warten, bis die Tabelle ACTIVE ist, auch der Index.

Die Labels in Schritt 3 und 4 habe ich nicht in der Doku nachgelesen. Ein GSI lässt sich auch nachträglich anlegen, siehe CLI unten.

## Schritte mit der CLI
```bash
TABLE=Bestellungen

# AttributeDefinitions: nur Attribute, die in einem Schluessel (Tabelle oder Index) vorkommen
cat > gsi.json <<'EOF'
[
  {
    "IndexName": "status-index",
    "KeySchema": [
      { "AttributeName": "status", "KeyType": "HASH" },
      { "AttributeName": "bestellDatum", "KeyType": "RANGE" }
    ],
    "Projection": { "ProjectionType": "ALL" }
  }
]
EOF
python3 -m json.tool gsi.json > /dev/null && echo "JSON ok"

aws dynamodb create-table --table-name $TABLE \
  --attribute-definitions \
    AttributeName=kundeId,AttributeType=S \
    AttributeName=bestellId,AttributeType=S \
    AttributeName=status,AttributeType=S \
    AttributeName=bestellDatum,AttributeType=S \
  --key-schema AttributeName=kundeId,KeyType=HASH AttributeName=bestellId,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST \
  --global-secondary-indexes file://gsi.json \
  --tags Key=Project,Value=webshop

aws dynamodb wait table-exists --table-name $TABLE
```
GSI nachträglich zu einer bestehenden Tabelle:
```bash
cat > gsi-neu.json <<'EOF'
[
  { "Create": {
      "IndexName": "status-index",
      "KeySchema": [
        { "AttributeName": "status", "KeyType": "HASH" },
        { "AttributeName": "bestellDatum", "KeyType": "RANGE" }
      ],
      "Projection": { "ProjectionType": "ALL" }
  } }
]
EOF
python3 -m json.tool gsi-neu.json > /dev/null && echo "JSON ok"
aws dynamodb update-table --table-name Bestellungen \
  --attribute-definitions AttributeName=status,AttributeType=S AttributeName=bestellDatum,AttributeType=S \
  --global-secondary-index-updates file://gsi-neu.json
```

## Prüfen, ob es geht
```bash
aws dynamodb describe-table --table-name Bestellungen --query 'Table.{
  Status:TableStatus, Key:KeySchema, Billing:BillingModeSummary.BillingMode,
  GSI:GlobalSecondaryIndexes[].[IndexName,IndexStatus,KeySchema,Projection.ProjectionType]}'
# erwartet: ACTIVE, kundeId HASH + bestellId RANGE, PAY_PER_REQUEST,
# status-index ACTIVE mit status HASH + bestellDatum RANGE, ALL
```

## Typische Fehler
- Fehler zu AttributeDefinitions → ein Attribut definiert, das in keinem Schlüssel vorkommt, oder eines vergessen → nur und alle Schlüsselattribute von Tabelle und Index definieren. Normale Attribute (Betrag, Name) werden nie definiert.
- Falscher Typ (Number statt String) → Schlüssel lassen sich nicht ändern → Tabelle neu anlegen. Beim GSI: Index löschen und neu anlegen.
- Query auf den Index findet ein Item nicht → dem Item fehlt `status` oder `bestellDatum`; laut Doku kommen nur Items mit allen Index-Schlüsselattributen in den Index → Attribut beim Schreiben mitgeben.
- `put-item` scheitert mit ValidationException → Index-Attribut mit falschem Typ geschrieben (z. B. Number statt String) → Typ wie im Index.
- Gerade geschriebenes Item fehlt im Index → GSIs werden asynchron nachgeführt (eventually consistent) → kurz warten.
- Abfrage auf `status` scheitert mit «reserved keyword» → `status` ist ein reserviertes Wort → `--expression-attribute-names '{"#s":"status"}'` (siehe [items-schreiben-lesen-abfragen.md](items-schreiben-lesen-abfragen.md)).
- Index liefert nicht alle Attribute → Projection `KEYS_ONLY` statt `ALL` → Index mit passender Projection neu bauen.
- Bei Provisioned-Tabellen fehlt beim GSI die Kapazität → bei On-Demand nicht nötig, bei Provisioned `ProvisionedThroughput` im Index angeben.

## Aufräumen
```bash
aws dynamodb delete-table --table-name Bestellungen
aws dynamodb wait table-not-exists --table-name Bestellungen
```
Ist Deletion protection an, zuerst ausschalten (`aws dynamodb update-table --table-name Bestellungen --no-deletion-protection-enabled`). Mit PITR legt DynamoDB beim Löschen ein System-Backup an, siehe [point-in-time-recovery.md](point-in-time-recovery.md).

## Passende Policys
- [../../Policy/dynamodb/dynamodb-voll-eine-tabelle.md](../../Policy/dynamodb/dynamodb-voll-eine-tabelle.md)
- [../../Policy/dynamodb/dynamodb-nur-lesen.md](../../Policy/dynamodb/dynamodb-nur-lesen.md)
- [../../Policy/dynamodb/dynamodb-ohne-loeschen.md](../../Policy/dynamodb/dynamodb-ohne-loeschen.md)
