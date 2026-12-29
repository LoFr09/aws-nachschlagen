[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler)

# DynamoDB einfach erklärt

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, nosql, tabelle, einfach erklärt, überblick, partition key, sort key, query oder scan, welche einstellung, unbekannte aufgabe

## Ziel
DynamoDB ist ein Karteikasten ohne Server. Du findest jede Karte über ihren Schlüssel.

## Wörter
| Wort | Heisst |
|---|---|
| Item | ein Eintrag (Karte) |
| Attribut | ein Feld, z. B. `betrag` |
| Partition Key | danach suchst du, z. B. Kunde |
| Sort Key | sortiert, z. B. Datum |
| GSI | zweiter Suchweg über andere Felder |
| Query / Scan | gezielt suchen / alles lesen |

## Was nehme ich?
| In der Aufgabe steht | Nimm |
|---|---|
| Zweites Suchfeld | [Tabelle mit GSI](tabelle-mit-partition-sort-key-und-gsi.md) |
| Suchen und ändern | [Items](items-schreiben-lesen-abfragen.md) |
| Viele Einträge laden | [Batch](batch-schreiben-aus-json-datei.md) |
| CSV aus S3 laden | [Import](import-aus-s3-csv.md) |
| Daten nach S3 | [Export](export-nach-s3.md) |
| Automatisch löschen | [TTL](ttl-aktivieren.md) |
| Auf Änderung reagieren | [Streams mit Lambda](streams-aktivieren.md) |
| Auf eine Uhrzeit zurück | [PITR](point-in-time-recovery.md) |
| Einmal sichern | [Backup](backup-on-demand-und-restore.md) |
| Zweite Region | [Global Table](global-table-zweite-region.md) |
| Nichts überschreiben | [Bedingung](bedingtes-schreiben-gegen-ueberschreiben.md) |
| Alles oder nichts | [Transaktion](transaktion-ueber-zwei-items.md) |
| Zugriff ohne Internet | [Gateway Endpoint](zugriff-nur-ueber-gateway-endpoint.md) |
| Antwort in Mikrosekunden | DAX (Zwischenspeicher) |

## Neue Aufgabe? So gehst du vor
1. Wonach suchst du? Das wird der Partition Key.
2. Datum oder Nummer dazu? Sort Key.
3. Noch eine andere Suche? GSI.
4. Keine Angabe zur Last? On-demand nehmen.

## Prüfen
Tabelle ist **Active**. **Explore table items** zeigt die Einträge.

## Typische Fehler
- Falscher Schlüssel → nicht änderbar, Tabelle neu anlegen.
- Nichts gefunden → Gross und klein zählt.
- `AccessDenied` → der Rolle fehlt die Tabelle. Für den GSI auch `/index/*`.
