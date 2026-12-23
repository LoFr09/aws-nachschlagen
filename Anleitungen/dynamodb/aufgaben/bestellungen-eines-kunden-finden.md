[Startseite](../../../README.md) · [DynamoDB](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Bestellungen eines Kunden finden, ohne die ganze Tabelle zu lesen

**Dienst:** DynamoDB · **Stichwörter:** query statt scan, gsi, global secondary index, partition key, sort key, bestellungen, kunde, status, begins_with, projection

## Aufgabe

Ein Shop speichert Bestellungen. Zwei Abfragen müssen schnell sein: alle Bestellungen eines Kunden, nach Datum sortiert, und alle Bestellungen mit einem bestimmten Status. Ein `Scan` ist nicht erlaubt.

## Lösung

*Idee:* Zuerst die Abfragen aufschreiben, dann die Schlüssel wählen. Der **Partition Key** ist das, wonach du suchst. Der **Sort Key** sortiert und grenzt ein.

| Abfrage | Schlüssel |
|---|---|
| Bestellungen eines Kunden nach Datum | Tabelle: `kunde` + `datum` |
| Bestellungen nach Status | GSI `status-index`: `status` + `datum` |

```bash
aws dynamodb create-table --table-name Bestellungen \
  --attribute-definitions AttributeName=kunde,AttributeType=S AttributeName=datum,AttributeType=S AttributeName=status,AttributeType=S \
  --key-schema AttributeName=kunde,KeyType=HASH AttributeName=datum,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST \
  --global-secondary-indexes '[{"IndexName":"status-index","KeySchema":[{"AttributeName":"status","KeyType":"HASH"},{"AttributeName":"datum","KeyType":"RANGE"}],"Projection":{"ProjectionType":"ALL"}}]'
aws dynamodb wait table-exists --table-name Bestellungen
aws dynamodb put-item --table-name Bestellungen \
  --item '{"kunde":{"S":"k-1"},"datum":{"S":"2027-01-15T10:00:00"},"status":{"S":"offen"}}'
```

Zwei Bestellungen in derselben Sekunde würden sich überschreiben. Kann das vorkommen, hänge die Bestellnummer an den Sort Key an.

## Prüfen

```bash
# Kunde, nur Januar
aws dynamodb query --table-name Bestellungen \
  --key-condition-expression "kunde = :k AND begins_with(datum, :m)" \
  --expression-attribute-values '{":k":{"S":"k-1"},":m":{"S":"2027-01"}}'

# Status über den Index. status ist ein reserviertes Wort, darum #s
aws dynamodb query --table-name Bestellungen --index-name status-index \
  --key-condition-expression "#s = :s" \
  --expression-attribute-names '{"#s":"status"}' \
  --expression-attribute-values '{":s":{"S":"offen"}}'
```

## Wenn es nicht geht

- `reserved keyword` → Namen mit `#` ersetzen, wie oben.
- `Query condition missed key schema element` → du suchst nach einem Feld, das kein Schlüssel ist. Es braucht einen GSI.
- Zu viele Attribute definiert → nur Felder angeben, die in einem Schlüssel vorkommen.

## Aufräumen

Tabelle löschen, der Index geht mit.
