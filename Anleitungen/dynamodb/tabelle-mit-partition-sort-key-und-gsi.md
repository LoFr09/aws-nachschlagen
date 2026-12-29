[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Tabelle mit Partition Key, Sort Key und GSI anlegen

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, tabelle, create-table, partition key, sort key, hash, range, gsi, global secondary index, projection, on-demand, pay_per_request, attribute definitions, key schema

## Ziel
Eine Tabelle für Bestellungen, suchbar nach Kunde und über einen zweiten Weg (GSI) nach Status.

## Schritte in der Konsole
1. DynamoDB → **Tables** → **Create table**, Name `Bestellungen`.
2. **Partition key** (danach suchst du) `kundeId`, String.
3. **Sort key** (sortiert) `bestellId`, String.
4. **Table settings**: **Customize settings**. Kapazität **On-demand** (zahlen pro Zugriff).
5. **Secondary indexes** → **Create global index**.
6. Partition key `status`, Sort key `bestellDatum`, beide String. Name `status-index`, Projection **All**.
7. Index bestätigen → **Create table**.

Andere Felder wie `betrag` legst du hier **nicht** an. Sie kommen mit den Einträgen.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nur ein Schlüssel | Sort key leer lassen |
| Schlüssel ist eine Zahl | Typ **Number** |
| Tabelle besteht schon | Tabelle → Reiter **Indexes** → neuen Index anlegen |
| gleicher Partition Key, andere Sortierung | lokaler Index (LSI), nur beim Anlegen |
| feste Kapazität | [Provisioned](on-demand-und-provisioned-umstellen.md) |

## Prüfen
Tabelle ist **Active**. Reiter **Indexes**: `status-index` ist **Active** mit `status` und `bestellDatum`.

## Typische Fehler
- Falscher Schlüssel oder Typ → nicht änderbar. Tabelle oder Index löschen und neu anlegen.
- Eintrag fehlt im Index → ihm fehlt `status` oder `bestellDatum`.
- Felder fehlen bei der Abfrage über den Index → Projection war nicht **All**.

## Aufräumen
Tabelle ankreuzen → **Delete**. Der Index und alle Daten gehen mit. Geht es nicht, zuerst **Deletion protection** ausschalten.

## Mehr dazu
[DynamoDB einfach erklärt](einfach-erklaert.md) · [Einträge schreiben und suchen](items-schreiben-lesen-abfragen.md) · [Policy: eine Tabelle](../../Policy/dynamodb/dynamodb-voll-eine-tabelle.md) · [AWS: GSI](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html)
