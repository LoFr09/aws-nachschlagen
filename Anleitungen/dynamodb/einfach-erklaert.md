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
| Zweites Suchfeld | [Tabelle erstellen (Schlüssel und Index)](tabelle-erstellen-schluessel-und-index.md) |
| Suchen und ändern | [Einträge anlegen, suchen, ändern, löschen](eintraege-anlegen-suchen-aendern-loeschen.md) |
| Viele Einträge laden | [Viele Einträge auf einmal laden (JSON)](viele-eintraege-auf-einmal-laden-json.md) |
| CSV aus S3 laden | [CSV-Datei in eine Tabelle laden (Import)](csv-datei-in-eine-tabelle-laden-import.md) |
| Daten nach S3 | [Tabelle nach S3 kopieren (Export)](tabelle-nach-s3-kopieren-export.md) |
| Automatisch löschen | [Alte Einträge automatisch löschen (TTL)](alte-eintraege-automatisch-loeschen-ttl.md) |
| Auf Änderung reagieren | [Bei Änderung in der Tabelle etwas starten (Streams)](bei-aenderung-in-der-tabelle-etwas-starten-streams.md) |
| Auf eine Uhrzeit zurück | [Tabelle auf eine frühere Uhrzeit zurücksetzen (PITR)](tabelle-auf-eine-fruehere-uhrzeit-zuruecksetzen-pitr.md) |
| Einmal sichern | [Tabelle von Hand sichern (Backup)](tabelle-von-hand-sichern-backup.md) |
| Zweite Region | [Tabelle in zwei Regionen (Global Table)](tabelle-in-zwei-regionen-global-table.md) |
| Nichts überschreiben | [Vorhandenes nicht überschreiben (Bedingung)](vorhandenes-nicht-ueberschreiben-bedingung.md) |
| Alles oder nichts | [Zwei Änderungen: alles oder nichts (Transaktion)](zwei-aenderungen-alles-oder-nichts-transaktion.md) |
| Zugriff ohne Internet | [Tabelle nur aus dem eigenen Netz erreichbar (Gateway Endpoint)](tabelle-nur-aus-dem-eigenen-netz-erreichbar-gateway-endpoint.md) |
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
