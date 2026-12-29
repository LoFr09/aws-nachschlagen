[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Eigenen Event Bus anlegen und Events senden

**Dienst:** EventBridge · **Stichwörter:** eventbridge, event bus, custom event bus, eigener bus, put-events, event senden, source, detail-type, detail, regel auf bus, event-bus-name, FailedEntryCount, custom event

## Ziel
Ein Event Bus ist ein Kanal für Ereignisse. AWS-Dienste nutzen den Bus `default`. Für dein eigenes Programm legst du einen eigenen an, hier `webshop-bus`. Bei einer Bestellung startet die Funktion `report-schreiber`.

## Voraussetzungen
Funktion besteht: [Funktion erstellen](../lambda/funktion-mit-eigener-rolle-erstellen.md).

## Schritte in der Konsole
1. EventBridge → **Event buses** → **Create event bus**. Gibt es eine Auswahl: **Custom Event Bus - Classic**. Nur dieser hat Regeln.
2. Name `webshop-bus` → **Create**.
3. `webshop-bus` öffnen → **Rules** → **Create rule** → **Advanced Builder**.
4. Name `bestellung-an-lambda`, **Rule with an event pattern** → **Next**.
5. **Custom pattern (JSON editor)**, einfügen → **Next**.
   ```json
   {
     "source": ["firma.webshop"],
     "detail-type": ["Bestellung erstellt"]
   }
   ```
6. **AWS service** → **Lambda function** → `report-schreiber` → **Next** bis **Create rule**.

Aus Python sendest du so. Die Rolle braucht `events:PutEvents` auf den Bus:
```python
import boto3, json

boto3.client("events").put_events(Entries=[{
    "EventBusName": "webshop-bus",
    "Source": "firma.webshop",
    "DetailType": "Bestellung erstellt",
    "Detail": json.dumps({"bestellung": "A-100"}),
}])
```

## Prüfen
1. **Event buses** → **Send events**.
2. Event bus `webshop-bus`, Event source `firma.webshop`, Detail type `Bestellung erstellt`, Event detail `{"bestellung": "A-100"}` → **Send**.
3. Im Log der Funktion steht ein neuer Aufruf.

## Typische Fehler
- Gesendet, aber nichts passiert → Event ging an `default` oder die Regel liegt dort. Beide müssen auf `webshop-bus` sein.
- Regel greift nicht → Source und Detail type müssen genau gleich geschrieben sein.
- `Detail` ungültig → im Code muss es Text sein, darum `json.dumps`.
- Funktion startet nicht → Ziel aus der Regel entfernen und neu hinzufügen, dann setzt die Konsole das Recht.

## Aufräumen
Zuerst Regel, dann Bus löschen.

## Mehr dazu
[EventBridge einfach erklärt](einfach-erklaert.md) · [In anderes Konto senden](events-in-anderes-konto-oder-region.md) · [Lambda-Recht](../../Policy/lambda/lambda-aufruf-durch-eventbridge.md) · [AWS: Event Bus anlegen](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-event-bus.html)
