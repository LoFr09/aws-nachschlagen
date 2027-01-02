[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# DynamoDB einfach erklärt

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
| Zweites Suchfeld | [Tabelle erstellen](tabelle-erstellen.md) |
| Suchen und ändern | [Einträge bearbeiten](eintraege-bearbeiten.md) |
| Viele Einträge laden | [JSON laden](json-laden.md) |
| CSV aus S3 laden | [CSV Import](csv-import.md) |
| Daten nach S3 | [S3 Export](s3-export.md) |
| Automatisch löschen | [Ablaufzeit (TTL)](ablaufzeit-ttl.md) |
| Auf Änderung reagieren | [Streams](streams.md) |
| Auf eine Uhrzeit zurück | [Zurücksetzen (PITR)](zuruecksetzen-pitr.md) |
| Einmal sichern | [Backup](backup.md) |
| Zweite Region | [Zwei Regionen](zwei-regionen.md) |
| Nichts überschreiben | [Nicht überschreiben](nicht-ueberschreiben.md) |
| Alles oder nichts | [Transaktion](transaktion.md) |
| Zugriff ohne Internet | [Gateway Endpoint](gateway-endpoint.md) |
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

---

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, nosql, tabelle, einfach erklärt, überblick, partition key, sort key, query oder scan, welche einstellung, unbekannte aufgabe
