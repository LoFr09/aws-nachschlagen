[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda bei Änderungen in einer DynamoDB-Tabelle auslösen

**Dienst:** Lambda, DynamoDB · **Stichwörter:** lambda, dynamodb streams, trigger, event source mapping, AWSLambdaDynamoDBExecutionRole, NEW_AND_OLD_IMAGES, TRIM_HORIZON, LATEST, insert, modify, remove, GetRecords, batchItemFailures

## Ziel
Ein Stream ist die Liste aller Änderungen an einer Tabelle. Jede Änderung startet deine Funktion.

## Voraussetzungen
[Funktion `report-schreiber`](funktion-mit-eigener-rolle-erstellen.md) und [Tabelle `Bestellungen`](../dynamodb/tabelle-mit-partition-sort-key-und-gsi.md), gleiche Region.

## Schritte in der Konsole
1. DynamoDB → `Bestellungen` → **Exports and streams** → **DynamoDB stream details** → **Turn on**.
2. **New and old images** → **Turn on stream**.
3. Lambda → `report-schreiber` → **Configuration** → **Permissions** → Rollennamen anklicken.
4. **Add permissions** → **Attach policies** → `AWSLambdaDynamoDBExecutionRole` hinzufügen.
5. Zurück zur Funktion → Tab **Code** → Code einfügen → **Deploy**:

```python
def lambda_handler(event, context):
    for record in event["Records"]:
        daten = record["dynamodb"]
        print(record["eventName"], daten["Keys"])
        print("neu:", daten.get("NewImage"))
        print("alt:", daten.get("OldImage"))
```

6. **Add trigger** → **DynamoDB** → Tabelle `Bestellungen`.
7. **Starting position** **Trim horizon** (von Anfang an).
8. Zusatzoptionen aufklappen → **Retry attempts** `3` → **Add**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Nur neue Einträge | im Code `if record["eventName"] == "INSERT":` |
| Nur Änderungen / Löschungen | `MODIFY` / `REMOVE` |
| Nur ab jetzt | **Starting position** **Latest** |
| Fehler aufheben | **On-failure destination**: Queue oder Topic |

## Prüfen
1. In der Tabelle einen Eintrag anlegen.
2. Lambda → **Monitor** → **View CloudWatch logs**: `INSERT`. Am Anfang dauert es einige Minuten.

## Typische Fehler
- Trigger abgelehnt → Schritt 4.
- Ein kaputter Eintrag blockiert alles → **Retry attempts** begrenzen, sonst bis 24 Stunden.
- Wert sieht aus wie `{"S": "OFFEN"}` → mit `["status"]["S"]` lesen.
- Endlosschleife → Funktion schreibt in dieselbe Tabelle.

## Aufräumen
**Configuration** → **Triggers** → Trigger löschen. Dann den Stream der Tabelle ausschalten.

## Mehr dazu
[Lambda einfach erklärt](einfach-erklaert.md) · [Policy: DynamoDB Stream](../../Policy/lambda/lambda-dynamodb-stream.md) · [AWS: DynamoDB-Trigger](https://docs.aws.amazon.com/lambda/latest/dg/services-dynamodb-eventsourcemapping.html) · [AWS: Standardwerte](https://docs.aws.amazon.com/lambda/latest/dg/services-ddb-params.html)
