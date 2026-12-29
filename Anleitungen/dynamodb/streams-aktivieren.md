[Startseite](../../README.md) · [DynamoDB](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# DynamoDB Streams aktivieren und an Lambda hängen

**Dienst:** DynamoDB · **Stichwörter:** dynamodb, streams, stream, change data capture, new and old images, stream view type, latest stream arn, shard, get-records, lambda trigger, event source mapping, starting position

## Ziel
Ein Stream ist die Liste aller Änderungen an der Tabelle. Bei jeder Änderung startet eine Lambda (Code ohne Server).

## Voraussetzungen
- [Tabelle `Bestellungen`](tabelle-mit-partition-sort-key-und-gsi.md).
- [Lambda `report-schreiber`](../lambda/funktion-mit-eigener-rolle-erstellen.md) in derselben Region.

## Schritte in der Konsole
1. DynamoDB → `Bestellungen` → Reiter **Exports and streams**.
2. **DynamoDB stream details** → **Turn on**.
3. **New and old images** (neuer und alter Inhalt) → **Turn on stream**.
4. Lambda → `report-schreiber` → **Configuration** → **Permissions** → Rolle anklicken.
5. **Add permissions** → **Attach policies** → `AWSLambdaDynamoDBExecutionRole` → **Add permissions**.
6. Zurück zur Lambda → **Add trigger** → **DynamoDB** → `Bestellungen`.
7. **Starting position** **Latest** → **Add**.

Zum Testen reicht dieser Code:
```python
def lambda_handler(event, context):
    for r in event["Records"]:
        print(r["eventName"], r["dynamodb"].get("NewImage"))
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nur der neue Inhalt | **New image** |
| nur welcher Eintrag | **Key attributes only** |
| auch frühere Änderungen | **Trim horizon** (höchstens 24 Stunden) |
| nur bei neuen Einträgen | im Code: `if r["eventName"] == "INSERT"` |

## Prüfen
Einen Eintrag anlegen. Lambda → **Monitor** → **View CloudWatch logs**: Dort steht `INSERT`.

## Typische Fehler
- Trigger lässt sich nicht anlegen → Schritt 5 fehlt.
- Nichts kommt nach Aus- und Einschalten → neuer Stream. Trigger neu anlegen.
- View type nicht änderbar → Stream aus- und wieder einschalten.
- Kein Eintrag im Log → Inhalt wirklich ändern.

## Aufräumen
Zuerst den Trigger löschen, dann den Stream ausschalten, dann Lambda und Tabelle.

## Mehr dazu
[DynamoDB einfach erklärt](einfach-erklaert.md) · [Trigger mit Fehlerbehandlung](../lambda/dynamodb-streams-trigger.md) · [Policy: Stream lesen](../../Policy/lambda/lambda-dynamodb-stream.md) · [AWS: Streams](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html)
