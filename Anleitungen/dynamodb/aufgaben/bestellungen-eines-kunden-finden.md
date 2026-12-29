[Startseite](../../../README.md) · [DynamoDB](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Bestellungen eines Kunden finden, ohne die ganze Tabelle zu lesen

**Dienst:** DynamoDB · **Stichwörter:** query statt scan, gsi, global secondary index, partition key, sort key, bestellungen, kunde, status, begins_with, projection

## Aufgabe
Ein Shop speichert Bestellungen. Zwei Abfragen müssen schnell sein:
- alle Bestellungen eines Kunden, nach Datum sortiert
- alle Bestellungen mit einem bestimmten Status

`Scan` (die ganze Tabelle lesen) ist nicht erlaubt.

## Lösung
<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

Zuerst die Abfragen aufschreiben, dann die Schlüssel wählen. **Partition Key** ist das, wonach du suchst. **Sort Key** sortiert.

| Abfrage | Schlüssel |
|---|---|
| Kunde nach Datum | Tabelle: `kunde` und `datum` |
| Status | GSI (zweiter Suchweg) `status-index`: `status` und `datum` |

1. DynamoDB → **Create table** → `Bestellungen`, Partition key `kunde`, Sort key `datum`, beide String.
2. **Customize settings** → **On-demand**.
3. **Create global index**: Partition key `status`, Sort key `datum`, Name `status-index`, Projection **All**.
4. **Create table**.
5. **Explore table items** → **Create item**: `kunde` = `k-1`, `datum` = `2027-01-15T10:00:00`, dazu String `status` = `offen`.

Zwei Bestellungen in derselben Sekunde überschreiben sich. Kann das vorkommen, hänge die Bestellnummer ans Datum an.

</details>

## Prüfen
Unter **Explore table items** auf **Query** stellen:
1. `kunde` = `k-1`, Sort key **Begins with** `2027-01` → **Run**: ein Eintrag.
2. Index `status-index` wählen, `status` = `offen` → **Run**: derselbe Eintrag.

## Wenn es nicht geht
- Feld lässt sich nicht als Schlüssel wählen → es braucht einen eigenen GSI.
- Index zeigt nichts → `status` fehlt im Eintrag oder ist anders geschrieben.
- Im Code «reserved keyword» → `#s` statt `status` benutzen.

## Aufräumen
Tabelle löschen, der Index geht mit.

## Mehr dazu
[DynamoDB einfach erklärt](../einfach-erklaert.md) · [Tabelle mit GSI](../tabelle-mit-partition-sort-key-und-gsi.md) · [Einträge suchen](../items-schreiben-lesen-abfragen.md)
