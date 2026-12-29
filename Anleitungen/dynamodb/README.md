[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# DynamoDB

Wofür: NoSQL-Tabellen.

**Neu hier oder unbekannte Aufgabe? Zuerst: [DynamoDB einfach erklärt](einfach-erklaert.md)**

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [Bestellungen eines Kunden finden, ohne die ganze Tabelle zu lesen](aufgaben/bestellungen-eines-kunden-finden.md) | query statt scan, gsi, global secondary index, partition key, sort key, bestellungen, kunde, status, begins_with, projection |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [DynamoDB einfach erklärt](einfach-erklaert.md) | dynamodb, nosql, tabelle, einfach erklärt, überblick, partition key, sort key, query oder scan, welche einstellung, unbekannte aufgabe |
| [Tabelle von Hand sichern und wiederherstellen](backup-on-demand-und-restore.md) | dynamodb, backup, on-demand backup, sicherung, restore, wiederherstellen, create-backup, restore-table-from-backup, TableAlreadyExistsException, BackupInUseException |
| [Viele Items aus einer JSON-Datei schreiben](batch-schreiben-aus-json-datei.md) | dynamodb, batch-write-item, batch write, viele items, json datei, daten laden, testdaten, seed, UnprocessedItems, batch_writer, boto3, 25 items, float types are not supported |
| [Nur schreiben, wenn eine Bedingung stimmt](bedingtes-schreiben-gegen-ueberschreiben.md) | dynamodb, condition expression, bedingtes schreiben, conditional write, attribute_not_exists, überschreiben verhindern, optimistic locking, version, ConditionalCheckFailedException, the conditional request failed |
| [Tabelle nach S3 exportieren](export-nach-s3.md) | dynamodb, export to s3, export-table-to-point-in-time, daten exportieren, sicherung nach s3, json.gz, athena, incremental export, PointInTimeRecoveryUnavailableException, pitr |
| [Tabelle in eine zweite Region replizieren (Global Table)](global-table-zweite-region.md) | dynamodb, global table, globale tabelle, replica, zweite region, multi-region, replikation, disaster recovery, replica-updates, AWSServiceRoleForDynamoDBReplication, last writer wins |
| [CSV aus S3 in eine neue Tabelle importieren](import-aus-s3-csv.md) | dynamodb, import from s3, csv, import-table, daten importieren, migration, neue tabelle, ItemValidationError, /aws-dynamodb/imports, header, trennzeichen |
| [Items schreiben, lesen, abfragen, ändern und löschen](items-schreiben-lesen-abfragen.md) | dynamodb, item, put-item, get-item, query, scan, update-item, delete-item, batch-write-item, key-condition-expression, begins_with, gsi abfragen, expression-attribute-names, reserved word, condition-expression |
| [Zwischen On-demand und Provisioned umstellen](on-demand-und-provisioned-umstellen.md) | dynamodb, kapazität, capacity mode, on-demand, provisioned, billing mode, PAY_PER_REQUEST, rcu, wcu, auto scaling, throttling, ProvisionedThroughputExceededException, application-autoscaling |
| [Point-in-time Recovery einschalten und Tabelle wiederherstellen](point-in-time-recovery.md) | dynamodb, pitr, point-in-time recovery, continuous backups, backup, restore, wiederherstellen, update-continuous-backups, restore-table-to-point-in-time, recovery period, latest restorable time, neue tabelle |
| [DynamoDB Streams aktivieren und an Lambda hängen](streams-aktivieren.md) | dynamodb, streams, stream, change data capture, new and old images, stream view type, latest stream arn, shard, get-records, lambda trigger, event source mapping, starting position |
| [Tabelle mit Partition Key, Sort Key und GSI anlegen](tabelle-mit-partition-sort-key-und-gsi.md) | dynamodb, tabelle, create-table, partition key, sort key, hash, range, gsi, global secondary index, projection, on-demand, pay_per_request, attribute definitions, key schema |
| [Zwei Items in einer Transaktion ändern](transaktion-ueber-zwei-items.md) | dynamodb, transaktion, transaction, transact-write-items, TransactWriteItems, alles oder nichts, acid, atomar, TransactionCanceledException, ConditionalCheckFailed, client request token, lagerbestand |
| [TTL aktivieren, damit Items von selbst ablaufen](ttl-aktivieren.md) | dynamodb, ttl, time to live, ablauf, ablaufzeit, expiration, epoch, unix zeit, sekunden, update-time-to-live, describe-time-to-live, automatisch löschen, session |
| [Zähler hochzählen ohne vorher zu lesen](zaehler-mit-update-expression.md) | dynamodb, zähler, counter, atomic counter, update expression, add, set, if_not_exists, hochzählen, inkrementieren, besucherzähler, update-item, return-values, UPDATED_NEW |
| [Tabelle nur über einen Gateway Endpoint erreichbar machen](zugriff-nur-ueber-gateway-endpoint.md) | dynamodb, gateway endpoint, vpc endpoint, privat, ohne nat, ohne internet, aws:SourceVpce, resource-based policy, ressourcenrichtlinie, route table, prefix list, put-resource-policy, explicit deny |
