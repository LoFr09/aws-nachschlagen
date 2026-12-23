[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# TTL aktivieren, damit Items von selbst ablaufen

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, ttl, time to live, ablauf, ablaufzeit, expiration, epoch, unix zeit, sekunden, update-time-to-live, describe-time-to-live, automatisch löschen, session

## Ziel
Items in `Bestellungen` mit dem Attribut `ablaufZeit` werden nach diesem Zeitpunkt automatisch gelöscht.

## Voraussetzungen
Tabelle `Bestellungen`, siehe [tabelle-mit-partition-sort-key-und-gsi.md](tabelle-mit-partition-sort-key-und-gsi.md). Das TTL-Attribut wird **nicht** in den AttributeDefinitions angelegt, es ist ein normales Attribut.

## Schritte in der Konsole
1. DynamoDB → Tables → `Bestellungen`.
2. Tab Additional settings → Abschnitt Time to Live (TTL) → Turn on.
3. TTL attribute name: `ablaufZeit` (Gross-/Kleinschreibung muss exakt zu den Items passen). Bestätigen.
4. Optional: die Vorschau-Funktion zeigt, welche Items zu einem simulierten Zeitpunkt ablaufen würden.

## Schritte mit der CLI
```bash
TABLE=Bestellungen

# 1. TTL einschalten
aws dynamodb update-time-to-live --table-name $TABLE \
  --time-to-live-specification Enabled=true,AttributeName=ablaufZeit

# 2. Item mit Ablaufzeit schreiben: Number, Unix-Zeit in SEKUNDEN (nicht Millisekunden)
EXP=$(date -d '+1 hour' +%s)
aws dynamodb put-item --table-name $TABLE --item '{
  "kundeId":    {"S": "K-300"},
  "bestellId":  {"S": "2026-12-04#B-2001"},
  "ablaufZeit": {"N": "'"$EXP"'"}
}'

# Bereits abgelaufenes Testitem (Zeitpunkt in der Vergangenheit)
OLD=$(date -d '-1 day' +%s)
aws dynamodb put-item --table-name $TABLE --item '{
  "kundeId":    {"S": "K-300"},
  "bestellId":  {"S": "2026-12-03#B-2000"},
  "ablaufZeit": {"N": "'"$OLD"'"}
}'
```

## Prüfen, ob es geht
```bash
aws dynamodb describe-time-to-live --table-name Bestellungen
# erwartet: "TimeToLiveStatus": "ENABLED" (direkt nach dem Einschalten zuerst "ENABLING"),
#           "AttributeName": "ablaufZeit"

date +%s   # aktuelle Unix-Zeit zum Vergleich
```
Das Löschen selbst prüfst du im Wettkampf nicht ab: Laut CLI-Hilfe löscht DynamoDB abgelaufene Items typischerweise innerhalb von zwei Tagen, und bis dahin erscheinen sie noch in Reads, Queries und Scans. Bewertet wird die TTL-Einstellung und dass die Items den richtigen Wert haben.

## Typische Fehler
- Items verschwinden nie → Attributname in den Items anders geschrieben als in der TTL-Einstellung (`ablaufzeit` vs. `ablaufZeit`) → exakt gleich schreiben.
- Items verschwinden nie → Zeit in Millisekunden gespeichert (liegt weit in der Zukunft) oder nicht als Number → Unix-Zeit in Sekunden, Typ `N` wie im CLI-Beispiel der Doku (`date +%s`).
- Abgelaufene Items tauchen in Abfragen noch auf → Löschen ist nicht sofort → bei Abfragen zusätzlich filtern: `--filter-expression "ablaufZeit > :jetzt"`.
- `update-time-to-live` scheitert mit ValidationException → TTL ist schon an, oder du hast innerhalb einer Stunde schon einmal geändert → mit `describe-time-to-live` prüfen; ist der Status schon richtig, ist nichts zu tun.
- Attributnamen ändern geht nicht direkt → TTL ausschalten und mit neuem Namen wieder einschalten (die Stunden-Sperre beachten).
- Nach einem Restore (PITR oder Backup) fehlt TTL → muss laut Doku auf der wiederhergestellten Tabelle neu eingestellt werden.

## Aufräumen
TTL ausschalten (nur nötig, wenn die Tabelle bleibt):
```bash
aws dynamodb update-time-to-live --table-name Bestellungen \
  --time-to-live-specification Enabled=false,AttributeName=ablaufZeit
```

## Passende Policys
- [../../Policy/dynamodb/dynamodb-voll-eine-tabelle.md](../../Policy/dynamodb/dynamodb-voll-eine-tabelle.md)
