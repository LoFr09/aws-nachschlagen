[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# DynamoDB

Wofür: NoSQL-Tabellen.

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Bestellungen eines Kunden finden, ohne die ganze Tabelle zu lesen](aufgaben/bestellungen-eines-kunden-finden.md) | query statt scan, gsi, global secondary index, partition key, sort key, bestellungen, kunde, status, begins_with, projection |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [Items per CLI schreiben, lesen, abfragen, ändern und löschen](items-schreiben-lesen-abfragen.md) | dynamodb, item, put-item, get-item, query, scan, update-item, delete-item, batch-write-item, key-condition-expression, begins_with, gsi abfragen, expression-attribute-names, reserved word, condition-expression |
| [Point-in-time Recovery einschalten und Tabelle wiederherstellen](point-in-time-recovery.md) | dynamodb, pitr, point-in-time recovery, continuous backups, backup, restore, wiederherstellen, update-continuous-backups, restore-table-to-point-in-time, recovery period, latest restorable time, neue tabelle |
| [DynamoDB Streams aktivieren und an Lambda hängen](streams-aktivieren.md) | dynamodb, streams, stream, change data capture, new and old images, stream view type, latest stream arn, shard, get-records, lambda trigger, event source mapping, starting position |
| [Tabelle mit Partition Key, Sort Key und GSI anlegen](tabelle-mit-partition-sort-key-und-gsi.md) | dynamodb, tabelle, create-table, partition key, sort key, hash, range, gsi, global secondary index, projection, on-demand, pay_per_request, attribute definitions, key schema |
| [TTL aktivieren, damit Items von selbst ablaufen](ttl-aktivieren.md) | dynamodb, ttl, time to live, ablauf, ablaufzeit, expiration, epoch, unix zeit, sekunden, update-time-to-live, describe-time-to-live, automatisch löschen, session |
